# pfSense-Master — Configuration complète

## Plan d'adressage pfSense-Master

| Interface | Port GNS3 | IP | Rôle |
|---|---|---|---|
| WAN1 | Ethernet0 | 172.16.0.1/30 | ISP1 (gateway 172.16.0.2) |
| WAN2 | Ethernet2 | 172.16.0.17/30 | ISP2 (gateway 172.16.0.18) |
| SYNC | Ethernet1 | 172.16.0.9/30 | CARP Sync vers pfSense-Slave |
| LAN1 | Ethernet3 | 10.0.0.10/30 | Vers Distribution-1 |
| LAN2 | Ethernet4 | 10.0.0.22/30 | Vers Distribution-2 |
| VIP CARP LAN1 | — | 10.0.0.9/30 | IP virtuelle partagée |
| VIP CARP LAN2 | — | 10.0.0.21/30 | IP virtuelle partagée |

---

## 1. Assignation des interfaces (Interfaces > Assignments)

```
vtnet0 → WAN1
vtnet1 → SYNC  (renommer OPT1 → SYNC)
vtnet2 → WAN2  (renommer OPT2 → WAN2)
vtnet3 → LAN1  (renommer LAN → LAN1)
vtnet4 → LAN2  (renommer OPT3 → LAN2)
```

## 2. Configuration des interfaces

### WAN1 (vtnet0)
```
Type : Static IPv4
IP   : 172.16.0.1 / 30
GW   : 172.16.0.2  → nommer WAN1_GW
```

### WAN2 (vtnet2)
```
Type : Static IPv4
IP   : 172.16.0.17 / 30
GW   : 172.16.0.18 → nommer WAN2_GW
```

### SYNC (vtnet1)
```
Type : Static IPv4
IP   : 172.16.0.9 / 30
GW   : aucune
```

### LAN1 (vtnet3)
```
Type : Static IPv4
IP   : 10.0.0.10 / 30
GW   : aucune
```

### LAN2 (vtnet4)
```
Type : Static IPv4
IP   : 10.0.0.22 / 30
GW   : aucune
```

---

## 3. Gateway Group Multi-WAN (System > Routing > Gateway Groups)

```
Nom           : FAILOVER_GW
WAN1_GW       : Tier 1
WAN2_GW       : Tier 2
Trigger Level : Member Down
```

---

## 4. NAT Outbound (Firewall > NAT > Outbound > Mode Hybrid)

Créer les règles suivantes (x2 pour WAN1 et WAN2) :

| Interface | Source | Translation |
|---|---|---|
| WAN1 | 192.168.10.0/24 | Interface Address |
| WAN1 | 192.168.20.0/24 | Interface Address |
| WAN1 | 192.168.30.0/24 | Interface Address |
| WAN1 | 192.168.40.0/24 | Interface Address |
| WAN1 | 192.168.50.0/24 | Interface Address |
| WAN2 | 192.168.10.0/24 | Interface Address |
| WAN2 | 192.168.20.0/24 | Interface Address |
| WAN2 | 192.168.30.0/24 | Interface Address |
| WAN2 | 192.168.40.0/24 | Interface Address |
| WAN2 | 192.168.50.0/24 | Interface Address |

---

## 5. Règles Firewall

### Firewall > Rules > WAN1
```
Action   : Pass
Protocol : UDP
Dest Port: 1194
Desc     : Allow OpenVPN entrant
```

### Firewall > Rules > LAN1
```
Action   : Pass
Protocol : Any
Source   : LAN1 net
Dest     : any
Gateway  : FAILOVER_GW
Desc     : Sortie Internet LAN1 via failover
```

### Firewall > Rules > LAN2
```
Action   : Pass
Protocol : Any
Source   : LAN2 net
Dest     : any
Gateway  : FAILOVER_GW
Desc     : Sortie Internet LAN2 via failover
```

### Firewall > Rules > OpenVPN
```
Action   : Pass
Protocol : Any
Source   : 10.10.10.0/24
Dest     : 192.168.10.0/24, 192.168.20.0/24, 192.168.30.0/24, 192.168.40.0/24, 192.168.50.0/24
Desc     : VPN clients acces interne
```

---

## 6. CARP / Haute Disponibilité

### VIP CARP (Firewall > Virtual IPs > Add)

```
VIP LAN1 :
  Type      : CARP
  Interface : LAN1
  Address   : 10.0.0.9 / 30
  VHID      : 1
  Password  : carp_secret
  Skew      : 0  (Master)

VIP LAN2 :
  Type      : CARP
  Interface : LAN2
  Address   : 10.0.0.21 / 30
  VHID      : 2
  Password  : carp_secret
  Skew      : 0  (Master)
```

### Synchronisation XMLRPC (System > High Availability Sync)
```
Sync Config to IP : 172.16.0.10  (pfSense-Slave sur lien SYNC)
Username          : admin
Password          : <mot_de_passe>

Synchronize States (pfsync) : ✓  sur interface SYNC

Sections a synchroniser :
  ✓ Rules
  ✓ NAT
  ✓ Virtual IPs
  ✓ DHCP Server
  ✓ OpenVPN
```

---

## 7. OSPF via package FRR (CRITIQUE — manquant avant)

### Installation
```
System > Package Manager > Available Packages
Rechercher : frr
Installer  : frr
```

### Configuration FRR (Services > FRR > Global)
```
Enable FRR : ✓
Default Router ID : 10.0.0.10
```

### Configuration OSPF (Services > FRR > OSPF)
```
Enable OSPF : ✓

Router ID   : 10.0.0.10

Interfaces a configurer :
  LAN1 (10.0.0.10/30)  → Area 0.0.0.0
  LAN2 (10.0.0.22/30)  → Area 0.0.0.0

Area 0.0.0.0 : activer

Redistribute :
  ✓ Connected routes
  ✓ Default route (pour injecter la route par defaut vers les Distribution)
```

### Configuration manuelle FRR via shell (Diagnostics > Command Prompt)
```bash
# Verifier que FRR tourne
ps aux | grep zebra

# Configuration OSPF complete
cat /usr/local/etc/frr/frr.conf
```

Si la GUI FRR ne suffit pas, utiliser le fichier de configuration direct :

```
frr version 8.x
frr defaults traditional
hostname pfSense-Master
!
router ospf
 ospf router-id 10.0.0.10
 network 10.0.0.8/30 area 0.0.0.0
 network 10.0.0.20/30 area 0.0.0.0
 redistribute connected
 default-information originate always
!
line vty
!
```

---

## 8. OpenVPN Serveur

### CA et Certificats (System > Cert. Manager)
```
CA :
  Nom    : CA_VPN_Computime
  Methode: Create internal CA
  Key    : 2048 bits
  Digest : SHA256

Certificat Serveur :
  Nom    : CERT_VPN_SERVER
  CA     : CA_VPN_Computime
  Type   : Server Certificate

Certificat Client :
  Nom    : CERT_VPN_CLIENT
  CA     : CA_VPN_Computime
  Type   : Client Certificate
```

### Serveur OpenVPN (VPN > OpenVPN > Servers > Add)
```
Mode              : Remote Access (SSL/TLS)
Protocol          : UDP
Interface         : WAN1
Port              : 1194
TLS Key           : Generate
CA                : CA_VPN_Computime
Server Cert       : CERT_VPN_SERVER
Encryption        : AES-256-GCM
Auth digest       : SHA256
Tunnel Network    : 10.10.10.0/24
Local Network     : 192.168.10.0/24, 192.168.20.0/24,
                    192.168.30.0/24, 192.168.40.0/24,
                    192.168.50.0/24
DNS Server 1      : 192.168.10.10
```

### Export profil client
```
System > Package Manager > openvpn-client-export (installer)
VPN > OpenVPN > Client Export → telecharger le .ovpn
```

---

## 9. Snort IDS/IPS

### Installation
```
System > Package Manager > Available Packages > snort > Install
```

### Configuration globale (Services > Snort > Global Settings)
```
Enable ET Open rules : ✓
Update Interval      : 12 hours
```

### Mise a jour des regles
```
Services > Snort > Updates > Update Rules
```

### Interfaces surveillees
```
Services > Snort > Snort Interfaces > Add

WAN1 :
  Enable Block Offenders : ✓
  Block Both Src+Dst     : ✓
  Kill States            : ✓
  Categories : emerging-threats, exploit, scan, web-attacks

WAN2 : (meme configuration)
```

---

## Notes importantes

1. OSPF via FRR est INDISPENSABLE pour que les Distribution recoivent
   la route par defaut (0.0.0.0/0) depuis pfSense.
   Sans FRR, les VLANs internes n'ont pas acces a Internet meme si
   pfSense lui-meme est connecte.

2. Les VIP CARP 10.0.0.9 et 10.0.0.21 doivent correspondre exactement
   aux IPs que Distribution-1 et Distribution-2 utilisent comme
   next-hop dans leurs tables OSPF.

3. La synchronisation XMLRPC recopie automatiquement cette configuration
   vers pfSense-Slave — ne pas reconfigurer manuellement pfSense-Slave
   sauf pour ses propres adresses IP d'interfaces.
