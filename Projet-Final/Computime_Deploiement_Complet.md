# 📋 Document de Déploiement Complet — Infrastructure Computime
> [!info] Présentation
> Architecture Réseau d'Entreprise Haute Disponibilité & Défense en Profondeur
> Simulateur : GNS3 + VMware | Technologies : Cisco IOS, pfSense, Windows Server, Linux
> Domaine AD : `computime.local` | Tunnel VPN : `10.10.10.0/24`
> Version conforme au schéma v3.1 (NAT3/NAT4/NAT1, Test-Ping VLAN10, PC-Admin sur Access-1)

---

## Table des matières
1. [[#1. Matrice des Liaisons Physiques]]
2. [[#2. Plan d'Adressage Complet]]
3. [[#3. Phase 1 — Topologie et Couche 2 (Switching L2)]]
4. [[#4. Phase 2 — Routage Interne, VRRP et OSPF (Couche 3)]]
5. [[#5. Configuration des Routeurs ISP]]
6. [[#6. Phase 3 — pfSense (CARP, Multi-WAN, OSPF, Snort, VPN)]]
7. [[#7. Phase 4 — Déploiement des Services Applicatifs]]
8. [[#8. Phase 5 — VPN Distant et Tests de Validation]]

---

# 1. Matrice des Liaisons Physiques

> [!info] Organisation de la topologie
> L'infrastructure est organisée en 5 couches : WAN (ISP1/ISP2), Périmètre (pfSense HA), Distribution L3 (VRRP/OSPF), Accès L2 (Trunks), Terminaux (Serveurs/Clients).

## 1.1 Liaisons WAN — ISP vers pfSense

> [!danger] Interfaces ISP
> Les interfaces des routeurs ISP sont de type **GigabitEthernet (Gi0/x)** et non E0/x — conformément à l'énoncé.

| Équipement Source | Interface Source | Équipement Destination | Interface Dest | Réseau / Rôle |
|---|---|---|---|---|
| Nœud NAT3 (GNS3) | — | ISP1 | Gi0/0 | Accès Internet FAI1 |
| Nœud NAT4 (GNS3) | — | ISP2 | Gi0/0 | Accès Internet FAI2 |
| ISP1 | Gi0/1 | pfSense-Master | vtnet0 (WAN1) | 172.16.0.0/30 |
| ISP1 | Gi0/2 | pfSense-Slave | vtnet2 (WAN2) | 172.16.0.12/30 |
| ISP2 | Gi0/1 | pfSense-Slave | vtnet0 (WAN1) | 172.16.0.4/30 |
| ISP2 | Gi0/2 | pfSense-Master | vtnet2 (WAN2) | 172.16.0.16/30 |
| Nœud NAT1 (GNS3) | — | Client1OpenVPN | e0 | Tunnel VPN 10.10.10.0/24 |

## 1.2 Liaison Sync CARP

| Équipement Source | Interface Source | Équipement Destination | Interface Dest | Réseau / Rôle |
|---|---|---|---|---|
| pfSense-Master | vtnet1 (SYNC) | pfSense-Slave | vtnet1 (SYNC) | 172.16.0.8/30 — CARP pfsync |

## 1.3 Liaisons LAN — pfSense vers Distribution

| Équipement Source | Interface Source | Équipement Destination | Interface Dest | Réseau |
|---|---|---|---|---|
| pfSense-Master | vtnet3 (LAN1) | Distribution-1 | Ethernet0/0 | 10.0.0.8/30 |
| pfSense-Master | vtnet4 (LAN2) | Distribution-2 | Ethernet0/1 | 10.0.0.20/30 |
| pfSense-Slave | vtnet3 (LAN1) | Distribution-2 | Ethernet0/0 | 10.0.0.12/30 |
| pfSense-Slave | vtnet4 (LAN2) | Distribution-1 | Ethernet0/1 | 10.0.0.16/30 |

## 1.4 Liaison Cœur OSPF

| Équipement Source | Interface Source | Équipement Destination | Interface Dest | Réseau / Rôle |
|---|---|---|---|---|
| Distribution-1 | Ethernet0/2 | Distribution-2 | Ethernet0/2 | 10.0.0.0/30 — OSPF Area 0 |

## 1.5 Liaisons Trunks L2 — Distribution vers Access

| Équipement Source | Interface Source | Équipement Destination | Interface Dest | Native VLAN |
|---|---|---|---|---|
| Distribution-1 | Ethernet0/3 | Access-1 | Ethernet0/0 | VLAN 40 |
| Distribution-1 | Ethernet1/0 | Access-2 | Ethernet0/2 | VLAN 40 |
| Distribution-2 | Ethernet0/3 | Access-2 | Ethernet0/0 | VLAN 40 |
| Distribution-2 | Ethernet1/0 | Access-1 | Ethernet0/2 | VLAN 40 |
| Access-1 | Ethernet0/1 | Access-2 | Ethernet0/1 | VLAN 40 (maillage) |

## 1.6 Liaisons Accès — Serveurs et Clients

| Switch | Interface | Terminal | VLAN |
|---|---|---|---|
| Access-1 | Ethernet0/3 | Server-Web (UbuntuWeb) | VLAN 10 Servers |
| Access-1 | Ethernet1/0 | ADDS+DNS (WinServer 2025) | VLAN 10 Servers |
| Access-1 | Ethernet1/1 | Tomcat+MySQL (Ubuntu) | VLAN 10 Servers |
| Access-1 | Ethernet1/2 | TrueNAS | VLAN 10 Servers |
| Access-1 | Ethernet1/3 | PC-Admin | VLAN 50 Admins |
| Access-1 | Ethernet2/0 | PC1 (Test-Ping) | VLAN 10 Servers |
| Access-2 | Ethernet0/3 | PC-Admin2 | VLAN 50 Admins |
| Access-2 | Ethernet1/1 | PC2 | VLAN 20 Production |
| Access-2 | Ethernet1/2 | PC2 | VLAN 20 Production |
| Access-2 | Ethernet1/3 | PC3 | VLAN 30 Sales |
| Access-2 | Ethernet2/0 | PC4 | VLAN 40 Management |

---

# 2. Plan d'Adressage Complet

## 2.1 VLANs et Réseaux LAN

| VLAN | Nom | Réseau | Passerelle VRRP | SVI Dist-1 | SVI Dist-2 | Équipements |
|---|---|---|---|---|---|---|
| 10 | Servers | 192.168.10.0/24 | 192.168.10.254 | .253 | .252 | SrvWeb(.200) ADDS(.10) Tomcat(.20) NAS(.100) Test-Ping(.30) |
| 20 | Production | 192.168.20.0/24 | 192.168.20.254 | .253 | .252 | PC2(.20) |
| 30 | Sales | 192.168.30.0/24 | 192.168.30.254 | .253 | .252 | PC3(.20) |
| 40 | Management | 192.168.40.0/24 | 192.168.40.254 | .253 | .252 | PC4(.30) |
| 50 | Admins | 192.168.50.0/24 | 192.168.50.254 | .253 | .252 | PC-Admin(.20) sur Access-1 / PC1(.30) sur Access-2 |

## 2.2 Liens Routés L3 — Cœur de Réseau

| Réseau | IP Équipement A | Équipement A | IP Équipement B | Équipement B |
|---|---|---|---|---|
| 10.0.0.0/30 | 10.0.0.1 | Distribution-1 (e0/2) | 10.0.0.2 | Distribution-2 (e0/2) |
| 10.0.0.8/30 | 10.0.0.9 | Distribution-1 (e0/0) | 10.0.0.10 | pfSense-Master (LAN1) |
| 10.0.0.16/30 | 10.0.0.17 | Distribution-1 (e0/1) | 10.0.0.18 | pfSense-Slave (LAN2) |
| 10.0.0.12/30 | 10.0.0.13 | Distribution-2 (e0/0) | 10.0.0.14 | pfSense-Slave (LAN1) |
| 10.0.0.20/30 | 10.0.0.21 | Distribution-2 (e0/1) | 10.0.0.22 | pfSense-Master (LAN2) |

## 2.3 Liens WAN et SYNC

| Réseau | IP pfSense | Interface | IP ISP/Peer | Équipement |
|---|---|---|---|---|
| 172.16.0.0/30 | 172.16.0.1 | pfSense-Master WAN1 | 172.16.0.2 | ISP1 (Gi0/1) |
| 172.16.0.4/30 | 172.16.0.5 | pfSense-Slave WAN1 | 172.16.0.6 | ISP2 (Gi0/1) |
| 172.16.0.8/30 | 172.16.0.9 | pfSense-Master SYNC | 172.16.0.10 | pfSense-Slave SYNC |
| 172.16.0.12/30 | 172.16.0.13 | pfSense-Slave WAN2 | 172.16.0.14 | ISP1 (Gi0/2) |
| 172.16.0.16/30 | 172.16.0.17 | pfSense-Master WAN2 | 172.16.0.18 | ISP2 (Gi0/2) |

## 2.4 VIPs CARP et Tunnel VPN

| Adresse IP | Type | Interface | Rôle |
|---|---|---|---|
| 10.0.0.9/30 | VIP CARP VHID 1 | LAN1 pfSense | Passerelle virtuelle → Distribution-1 |
| 10.0.0.21/30 | VIP CARP VHID 2 | LAN2 pfSense | Passerelle virtuelle → Distribution-2 |
| 10.10.10.0/24 | Tunnel OpenVPN | — | Plage IP clients VPN distants |

## 2.5 Stratégie VRRP et STP

| VLAN | Nom | VRRP Master | Priorité Master | STP Root | Priorité Backup |
|---|---|---|---|---|---|
| 10 | Servers | Distribution-1 | 150 | Distribution-1 (4096) | Distribution-2 (8192) |
| 20 | Production | Distribution-1 | 150 | Distribution-1 (4096) | Distribution-2 (8192) |
| 30 | Sales | Distribution-2 | 150 | Distribution-2 (4096) | Distribution-1 (8192) |
| 40 | Management | Distribution-2 | 150 | Distribution-2 (4096) | Distribution-1 (8192) |
| 50 | Admins | Distribution-1 | 150 | Distribution-1 (4096) | Distribution-2 (8192) |

---

# 3. Phase 1 — Topologie et Couche 2 (Switching L2)

> [!info] Ordre d'exécution
> 1. Créer les VLANs sur les 4 switchs
> 2. Activer Rapid-PVST+ et configurer les priorités STP
> 3. Configurer les trunks (Native VLAN 40)
> 4. Configurer les ports d'accès

## 3.1 Création des VLANs — Les 4 Switchs

> [!tip] Commandes identiques sur Distribution-1, Distribution-2, Access-1, Access-2

```cisco
enable
configure terminal
spanning-tree mode rapid-pvst
!
vlan 10
 name servers
!
vlan 20
 name production
!
vlan 30
 name sales
!
vlan 40
 name management
!
vlan 50
 name admins
!
exit
do show vlan brief
```

**Résultat attendu :**
```
VLAN Name          Status    Ports
10   servers       active
20   production    active
30   sales         active
40   management    active
50   admins        active
```

## 3.2 Priorités STP

### Distribution-1 (Root pour VLAN 10, 20, 50)

```cisco
spanning-tree vlan 10,20,50 priority 4096
spanning-tree vlan 30,40 priority 8192
```

### Distribution-2 (Root pour VLAN 30, 40)

```cisco
spanning-tree vlan 30,40 priority 4096
spanning-tree vlan 10,20,50 priority 8192
```

## 3.3 Configuration des Trunks

> [!warning] Native VLAN
> Le **VLAN 40 (Management)** est le Native VLAN sur tous les trunks, conformément au PEP v3.0.

### Distribution-1 — Trunks vers Access

```cisco
interface Gi0/3
 description Trunk-vers-Access-1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 40
 switchport trunk allowed vlan 10,20,30,40,50
 spanning-tree link-type point-to-point
 no shutdown
!
interface Gi1/0
 description Trunk-croise-vers-Access-2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 40
 switchport trunk allowed vlan 10,20,30,40,50
 spanning-tree link-type point-to-point
 no shutdown
```

### Distribution-2 — Trunks vers Access

```cisco
interface Gi0/3
 description Trunk-vers-Access-2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 40
 switchport trunk allowed vlan 10,20,30,40,50
 spanning-tree link-type point-to-point
 no shutdown
!
interface Gi1/0
 description Trunk-croise-vers-Access-1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 40
 switchport trunk allowed vlan 10,20,30,40,50
 spanning-tree link-type point-to-point
 no shutdown
```

### Access-1 — Trunks vers Distribution et Access-2

```cisco
interface Ethernet0/0
 description Trunk-vers-Distribution-1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 40
 switchport trunk allowed vlan 10,20,30,40,50
 spanning-tree link-type point-to-point
 no shutdown
!
interface Ethernet0/1
 description Maillage-direct-vers-Access-2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 40
 switchport trunk allowed vlan 10,20,30,40,50
 spanning-tree link-type point-to-point
 no shutdown
!
interface Ethernet0/2
 description Trunk-croise-vers-Distribution-2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 40
 switchport trunk allowed vlan 10,20,30,40,50
 spanning-tree link-type point-to-point
 no shutdown
```

### Access-2 — Trunks vers Distribution et Access-1

```cisco
interface Ethernet0/0
 description Trunk-vers-Distribution-2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 40
 switchport trunk allowed vlan 10,20,30,40,50
 spanning-tree link-type point-to-point
 no shutdown
!
interface Ethernet0/1
 description Maillage-direct-vers-Access-1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 40
 switchport trunk allowed vlan 10,20,30,40,50
 spanning-tree link-type point-to-point
 no shutdown
!
interface Ethernet0/2
 description Trunk-croise-vers-Distribution-1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 40
 switchport trunk allowed vlan 10,20,30,40,50
 spanning-tree link-type point-to-point
 no shutdown
```

## 3.4 Ports d'Accès — Access-1 (Serveurs VLAN 10 + PC-Admin)

```cisco
interface Ethernet0/3
 description Vers-Server-Web
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree link-type point-to-point
 no shutdown
!
interface Ethernet1/0
 description Vers-ADDS-DNS
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree link-type point-to-point
 no shutdown
!
interface Ethernet1/1
 description Vers-Tomcat-MySQL
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree link-type point-to-point
 no shutdown
!
interface Ethernet1/2
 description Vers-TrueNAS
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree link-type point-to-point
 no shutdown
!
interface Ethernet1/3
 description Vers-PC-Admin-VLAN50
 switchport mode access
 switchport access vlan 50
 spanning-tree portfast
 spanning-tree link-type point-to-point
 no shutdown
!
interface Ethernet2/0
 description Vers-Test-Ping-VLAN10
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree link-type point-to-point
 no shutdown
```

## 3.5 Ports d'Accès — Access-2 (Clients)

```cisco
interface Ethernet0/3
 description Vers-PC-Admin2-VLAN50
 switchport mode access
 switchport access vlan 50
 spanning-tree portfast
 spanning-tree link-type point-to-point
 no shutdown
!
interface Ethernet1/0
 description Vers-PC1-VLAN50
 switchport mode access
 switchport access vlan 50
 spanning-tree portfast
 spanning-tree link-type point-to-point
 no shutdown
!
interface Ethernet1/1
 description Vers-PC2-VLAN20
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
 spanning-tree link-type point-to-point
 no shutdown
!
interface Ethernet1/2
 description Vers-PC3-VLAN30
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
 spanning-tree link-type point-to-point
 no shutdown
!
interface Ethernet1/3
 description Vers-PC4-VLAN40
 switchport mode access
 switchport access vlan 40
 spanning-tree portfast
 spanning-tree link-type point-to-point
 no shutdown
```

> [!warning] Réorganisation des terminaux vs version précédente
> - **PC-Admin (192.168.50.20)** → Access-1 (Ethernet1/3) — VLAN 50
> - **Test-Ping / PC1 VLAN10 (192.168.10.30)** → Access-1 (Ethernet2/0) — VLAN 10
> - **PC-Admin2 / PC1 VLAN50 (192.168.50.30)** → Access-2 (Ethernet0/3 et Ethernet1/0)
> - **PC2 (192.168.20.20)** → Access-2 (Ethernet1/1) — VLAN 20 (seul PC en Production)

## 3.6 Vérifications Phase 1

```cisco
show vlan brief
show interfaces trunk
show spanning-tree vlan 10
show spanning-tree vlan 40
```

> [!success] Critères de validation
> - VLAN 10/20/30/40/50 actifs sur les 4 switchs
> - Colonne "Native vlan" = 40 sur tous les trunks
> - Root ID VLAN 10/20/50 = Distribution-1 (priorité 4096)
> - Root ID VLAN 30/40 = Distribution-2 (priorité 4096)
> - Aucun message `%CDP-4-NATIVE_VLAN_MISMATCH`

---

# 4. Phase 2 — Routage Interne, VRRP et OSPF (Couche 3)

> [!info] Ordre d'exécution
> 1. Activer `ip routing`
> 2. Configurer les interfaces routées vers pfSense et lien Cœur
> 3. Configurer les SVI + VRRP
> 4. Configurer OSPF Area 0
> 5. Créer et appliquer les ACL
> 6. **Valider AVANT d'appliquer les ACL**

## 4.1 Interfaces Routées — Distribution-1

```cisco
ip routing
!
interface Gi0/0
 no switchport
 ip address 10.0.0.9 255.255.255.248
 description Vers-pfSense-Master-LAN1
 no shutdown
!
interface Gi0/2
 no switchport
 ip address 10.0.0.25 255.255.255.248
 description Vers-pfSense-Slave-LAN2
 no shutdown
!
interface Gi0/1
 no switchport
 ip address 10.0.0.1 255.255.255.248
 ip ospf 10 area 0
 ip ospf network point-to-point
 description Lien-Coeur-OSPF-vers-Distribution-2
 no shutdown
```

## 4.2 Interfaces Routées — Distribution-2

```cisco
ip routing
!
interface Gi0/0
 no switchport
 ip address 10.0.0.17 255.255.255.248
 description Vers-pfSense-Slave-LAN1
 no shutdown
!
interface Gi0/2
 no switchport
 ip address 10.0.0.34 255.255.255.248
 description Vers-pfSense-Master-LAN2
 no shutdown
!
interface Gi0/1
 no switchport
 ip address 10.0.0.2 255.255.255.248
 ip ospf 10 area 0
 ip ospf network point-to-point
 description Lien-Coeur-OSPF-vers-Distribution-1
 no shutdown
```

## 4.3 SVI + VRRP — Distribution-1 (Master VLAN 10/20/50)

```cisco
interface Vlan10
 ip address 192.168.10.253 255.255.255.0
 ip helper-address 192.168.10.10
 vrrp 10 ip 192.168.10.254
 vrrp 10 priority 150
 vrrp 10 preempt
 no shutdown
!
interface Vlan20
 ip address 192.168.20.253 255.255.255.0
 ip helper-address 192.168.10.10
 vrrp 20 ip 192.168.20.254
 vrrp 20 priority 150
 vrrp 20 preempt
 no shutdown
!
interface Vlan30
 ip address 192.168.30.253 255.255.255.0
 ip helper-address 192.168.10.10
 vrrp 30 ip 192.168.30.254
 vrrp 30 priority 100
 vrrp 30 preempt
 no shutdown
!
interface Vlan40
 ip address 192.168.40.253 255.255.255.0
 ip helper-address 192.168.10.10
 vrrp 40 ip 192.168.40.254
 vrrp 40 priority 100
 vrrp 40 preempt
 no shutdown
!
interface Vlan50
 ip address 192.168.50.253 255.255.255.0
 ip helper-address 192.168.10.10
 vrrp 50 ip 192.168.50.254
 vrrp 50 priority 150
 vrrp 50 preempt
 no shutdown
```

## 4.4 SVI + VRRP — Distribution-2 (Master VLAN 30/40)

```cisco
interface Vlan10
 ip address 192.168.10.252 255.255.255.0
 ip helper-address 192.168.10.10
 vrrp 10 ip 192.168.10.254
 vrrp 10 priority 100
 vrrp 10 preempt
 no shutdown
!
interface Vlan20
 ip address 192.168.20.252 255.255.255.0
 ip helper-address 192.168.10.10
 vrrp 20 ip 192.168.20.254
 vrrp 20 priority 100
 vrrp 20 preempt
 no shutdown
!
interface Vlan30
 ip address 192.168.30.252 255.255.255.0
 ip helper-address 192.168.10.10
 vrrp 30 ip 192.168.30.254
 vrrp 30 priority 150
 vrrp 30 preempt
 no shutdown
!
interface Vlan40
 ip address 192.168.40.252 255.255.255.0
 ip helper-address 192.168.10.10
 vrrp 40 ip 192.168.40.254
 vrrp 40 priority 150
 vrrp 40 preempt
 no shutdown
!
interface Vlan50
 ip address 192.168.50.252 255.255.255.0
 ip helper-address 192.168.10.10
 vrrp 50 ip 192.168.50.254
 vrrp 50 priority 100
 vrrp 50 preempt
 no shutdown
```

## 4.5 OSPF Area 0 — Distribution-1

```cisco
router ospf 10
 router-id 1.1.1.1
 network 10.0.0.8 0.0.0.7 area 0
 network 10.0.0.24 0.0.0.7 area 0
 network 10.0.0.0 0.0.0.7 area 0
 network 192.168.10.0 0.0.0.255 area 0
 network 192.168.20.0 0.0.0.255 area 0
 network 192.168.30.0 0.0.0.255 area 0
 network 192.168.40.0 0.0.0.255 area 0
 network 192.168.50.0 0.0.0.255 area 0
 passive-interface Vlan10
 passive-interface Vlan20
 passive-interface Vlan30
 passive-interface Vlan40
 passive-interface Vlan50
 default-information originate
```

## 4.6 OSPF Area 0 — Distribution-2

```cisco
router ospf 10
 router-id 2.2.2.2
 network 10.0.0.16 0.0.0.7 area 0
 network 10.0.0.32 0.0.0.7 area 0
 network 10.0.0.0 0.0.0.7 area 0
 network 192.168.10.0 0.0.0.255 area 0
 network 192.168.20.0 0.0.0.255 area 0
 network 192.168.30.0 0.0.0.255 area 0
 network 192.168.40.0 0.0.0.255 area 0
 network 192.168.50.0 0.0.0.255 area 0
 passive-interface Vlan10
 passive-interface Vlan20
 passive-interface Vlan30
 passive-interface Vlan40
 passive-interface Vlan50
 default-information originate
```

## 4.7 ACLs de Sécurité Interne

> [!danger] Limitation image IOU Adventerprise
> Ne **jamais** combiner `eq <port>` et `log` sur la même ligne ACL — génère une erreur `Ambiguous command` même en saisie manuelle. Omettre `log` sur les lignes contenant `eq`.

> [!warning] Application
> Appliquer les ACL sur les **deux** Distribution (Distribution-1 ET Distribution-2) — sinon une bascule VRRP expose une faille.

### ACL_SALES — VLAN 30 : Internet + ServerWeb uniquement

```cisco
ip access-list extended ACL_SALES
 permit tcp 192.168.30.0 0.0.0.255 host 192.168.10.200 eq 80
 permit tcp 192.168.30.0 0.0.0.255 host 192.168.10.200 eq 443
 permit udp 192.168.30.0 0.0.0.255 host 192.168.10.10 eq 53
 permit tcp 192.168.30.0 0.0.0.255 host 192.168.10.10 eq 53
 deny   ip 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255 log
 deny   ip 192.168.30.0 0.0.0.255 192.168.20.0 0.0.0.255 log
 deny   ip 192.168.30.0 0.0.0.255 192.168.40.0 0.0.0.255 log
 deny   ip 192.168.30.0 0.0.0.255 192.168.50.0 0.0.0.255 log
 permit ip 192.168.30.0 0.0.0.255 any
```

### ACL_PRODUCTION — VLAN 20 : Tomcat (8080) + MySQL (3306) uniquement

```cisco
ip access-list extended ACL_PRODUCTION
 permit tcp 192.168.20.0 0.0.0.255 host 192.168.10.20 eq 8080
 permit tcp 192.168.20.0 0.0.0.255 host 192.168.10.20 eq 3306
 permit udp 192.168.20.0 0.0.0.255 host 192.168.10.10 eq 53
 permit tcp 192.168.20.0 0.0.0.255 host 192.168.10.10 eq 53
 deny   ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255 log
 deny   ip 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255 log
 deny   ip 192.168.20.0 0.0.0.255 192.168.40.0 0.0.0.255 log
 deny   ip 192.168.20.0 0.0.0.255 192.168.50.0 0.0.0.255 log
 permit ip 192.168.20.0 0.0.0.255 any
```

### Application sur les SVI — Distribution-1 et Distribution-2

```cisco
interface Vlan30
 ip access-group ACL_SALES in
!
interface Vlan20
 ip access-group ACL_PRODUCTION in
```

> [!info] VLAN 40 (Management) et VLAN 50 (Admins)
> Aucune ACL définie dans le PEP v3.0 pour ces VLANs. VLAN 50 = accès total any-to-any pour les administrateurs IT.

## 4.8 Vérifications Phase 2

```cisco
show ip ospf neighbor
! Attendu : Distribution-1 voit Distribution-2 en FULL/- (point-to-point)

show vrrp brief
! Attendu : Dist-1 Master VLAN 10/20/50, Dist-2 Master VLAN 30/40

show ip route
! Attendu : routes C (connected) + routes O (OSPF) depuis l'autre Distribution
! La route O* 0.0.0.0/0 apparaîtra après configuration FRR sur pfSense
```

> [!success] Test inter-Distribution
> ```
> Distribution-1#ping 192.168.40.252 source vlan 40
> Distribution-2#ping 192.168.40.253 source vlan 40
> ```
> Les deux doivent répondre 5/5 avant de passer à la Phase 3.

---

# 5. Configuration des Routeurs ISP

> [!danger] Type d'interfaces
> Les interfaces des routeurs ISP sont **GigabitEthernet (Gi0/x)** — pas Ethernet.

## 5.1 ISP1

```cisco
hostname ISP1
no ip domain-lookup
!
interface Gi0/0
 description Vers-NAT-GNS3-Internet
 ip address dhcp
 no shutdown
!
interface Gi0/1
 description Vers-pfSense-Master-WAN1
 ip address 172.16.0.2 255.255.255.248
 no shutdown
!
interface Gi0/2
 description Vers-pfSense-Slave-WAN2
 ip address 172.16.0.9 255.255.255.248
 no shutdown
!
ip route 0.0.0.0 0.0.0.0 Gi0/0
ip route 192.168.10.0 255.255.255.0 172.16.0.1
ip route 192.168.20.0 255.255.255.0 172.16.0.1
ip route 192.168.30.0 255.255.255.0 172.16.0.1
ip route 192.168.40.0 255.255.255.0 172.16.0.1
ip route 192.168.50.0 255.255.255.0 172.16.0.1
ip route 10.10.10.0 255.255.255.0 172.16.0.1
ip route 192.168.10.0 255.255.255.0 172.16.0.10 10
ip route 192.168.20.0 255.255.255.0 172.16.0.10 10
ip route 192.168.30.0 255.255.255.0 172.16.0.10 10
ip route 192.168.40.0 255.255.255.0 172.16.0.10 10
ip route 192.168.50.0 255.255.255.0 172.16.0.10 10
```

## 5.2 ISP2

```cisco
hostname ISP2
no ip domain-lookup
!
interface Gi0/0
 description Vers-NAT-GNS3-Internet
 ip address dhcp
 no shutdown
!
interface Gi0/1
 description Vers-pfSense-Slave-WAN1
 ip address 172.16.0.18 255.255.255.248
 no shutdown
!
interface Gi0/2
 description Vers-pfSense-Master-WAN2
 ip address 172.16.0.26 255.255.255.248
 no shutdown
!
ip route 0.0.0.0 0.0.0.0 Gi0/0
ip route 192.168.10.0 255.255.255.0 172.16.0.17
ip route 192.168.20.0 255.255.255.0 172.16.0.17
ip route 192.168.30.0 255.255.255.0 172.16.0.17
ip route 192.168.40.0 255.255.255.0 172.16.0.17
ip route 192.168.50.0 255.255.255.0 172.16.0.17
ip route 10.10.10.0 255.255.255.0 172.16.0.17
ip route 192.168.10.0 255.255.255.0 172.16.0.25 10
ip route 192.168.20.0 255.255.255.0 172.16.0.25 10
ip route 192.168.30.0 255.255.255.0 172.16.0.25 10
ip route 192.168.40.0 255.255.255.0 172.16.0.25 10
ip route 192.168.50.0 255.255.255.0 172.16.0.25 10
```

## 5.3 Nœuds NAT GNS3 — Accès Internet

> [!tip] Nouvelle architecture Internet (schéma v3.1)
> Le schéma utilise désormais **NAT3** (relié à ISP1), **NAT4** (relié à ISP2) et **NAT1** (relié au Client1OpenVPN) — tous des nœuds NAT GNS3 natifs. Cette approche est plus fiable que les nœuds Cloud avec GNS3 VM car le nœud NAT gère automatiquement la traduction vers l'interface réseau de la GNS3 VM.

Avec les nœuds NAT GNS3, `ip address dhcp` sur `Gi0/0` des ISP suffit — pas de configuration supplémentaire côté GNS3. Le nœud NAT attribue automatiquement une IP en `192.168.122.x/24` avec passerelle `192.168.122.1` et accès Internet.

```cisco
! Vérification après démarrage d'ISP1 :
ISP1#show ip interface brief
! Gi0/0 doit afficher une IP en 192.168.122.x

ISP1#ping 8.8.8.8
! Doit répondre 5/5 — confirme l'accès Internet via NAT3
```

---

# 6. Phase 3 — pfSense (CARP, Multi-WAN, OSPF, Snort, VPN)

## 6.1 Adressage des Interfaces

### pfSense-Master

| Interface logique | Port physique | IP / Masque    | Gateway               | Rôle                |
| ----------------- | ------------- | -------------- | --------------------- | ------------------- |
| WAN1              | vtnet0        | 172.16.0.1/29  | 172.16.0.2 (WAN1_GW)  | ISP1 principal      |
| WAN2              | vtnet2        | 172.16.0.25/29 | 172.16.0.26 (WAN2_GW) | ISP2 secours        |
| SYNC              | vtnet1        | 172.16.0.33/29 | aucune                | CARP pfsync         |
| LAN1              | vtnet3        | 10.0.0.10/29   | aucune                | Vers Distribution-1 |
| LAN2              | vtnet4        | 10.0.0.33/29   | aucune                | Vers Distribution-2 |

### pfSense-Slave

| Interface logique | Port physique | IP / Masque    | Gateway               | Rôle                |
| ----------------- | ------------- | -------------- | --------------------- | ------------------- |
| WAN1              | vtnet0        | 172.16.0.17/29 | 172.16.0.18 (WAN1_GW) | ISP2 local Tier 1   |
| WAN2              | vtnet2        | 172.16.0.9/29  | 172.16.0.14 (WAN2_GW) | ISP1 local Tier 2   |
| SYNC              | vtnet1        | 172.16.0.34/29 | aucune                | CARP pfsync         |
| LAN1              | vtnet3        | 10.0.0.18/29   | aucune                | Vers Distribution-2 |
| LAN2              | vtnet4        | 10.0.0.26/29   | aucune                | Vers Distribution-1 |

## 6.2 Gateway Group Multi-WAN

```
Chemin GUI : System > Routing > Gateway Groups > Add

Nom           : FAILOVER_GW
WAN1_GW       → Tier 1  (lien prioritaire)
WAN2_GW       → Tier 2  (lien de secours)
Trigger Level : Member Down
```

> [!danger] Erreur fréquente
> La règle Firewall LAN doit **explicitement référencer FAILOVER_GW** dans le champ Gateway — sans ça, aucun failover ne se produit même si le groupe est bien configuré.

## 6.3 NAT Outbound

```
Chemin GUI : Firewall > NAT > Outbound > Mode Hybrid

Créer 10 règles (5 réseaux × 2 WAN) :
  Interface : WAN1 | Source : 192.168.10.0/24 | Translation : Interface Address
  Interface : WAN1 | Source : 192.168.20.0/24 | Translation : Interface Address
  Interface : WAN1 | Source : 192.168.30.0/24 | Translation : Interface Address
  Interface : WAN1 | Source : 192.168.40.0/24 | Translation : Interface Address
  Interface : WAN1 | Source : 192.168.50.0/24 | Translation : Interface Address
  ↕ Dupliquer les 5 règles avec Interface : WAN2
```

## 6.4 Règles Firewall

### WAN1 et WAN2 — Autoriser OpenVPN entrant

```
Chemin GUI : Firewall > Rules > WAN1 > Add
  Action   : Pass
  Protocol : UDP
  Dest Port: 1194
  Desc     : Allow-OpenVPN-entrant
```

### LAN1 et LAN2 — Sortie Internet via failover

```
Chemin GUI : Firewall > Rules > LAN1 > Add
  Action   : Pass
  Protocol : Any
  Source   : LAN1 net
  Dest     : any
  Gateway  : FAILOVER_GW     ← OBLIGATOIRE
  Desc     : Sortie-Internet-failover

(Répéter pour LAN2)
```

### Interface OpenVPN — Accès interne

```
Chemin GUI : Firewall > Rules > OpenVPN > Add
  Action   : Pass
  Protocol : Any
  Source   : 10.10.10.0/24
  Dest     : 192.168.10.0/24, 192.168.20.0/24,
             192.168.30.0/24, 192.168.40.0/24, 192.168.50.0/24
  Desc     : VPN-clients-acces-interne
```

## 6.5 VIP CARP

```
Chemin GUI : Firewall > Virtual IPs > Add

Sur pfSense-Master uniquement (répliqué vers Slave par XMLRPC) :

VIP 1 :
  Type      : CARP
  Interface : LAN1
  Address   : 10.0.0.11/29
  VHID      : 1
  Password  : <carp_secret>
  Skew      : 0  (Master)

VIP 2 :
  Type      : CARP
  Interface : LAN2
  Address   : 10.0.0.35/29
  VHID      : 2
  Password  : <carp_secret>
  Skew      : 0  (Master)
```

### pfSense-Slave — Après synchronisation, ajuster le Skew

```
Firewall > Virtual IPs > Edit chaque VIP
  Skew : 100  (garantit le rôle Backup)
```

## 6.6 Synchronisation XMLRPC

```
Chemin GUI : System > High Availability Sync

Synchronize Config to IP      : 172.16.0.33  (SYNC Slave)
Remote System Username        : admin
Remote System Password        : <mot_de_passe>
Synchronize States (pfsync)   : ✓  sur interface SYNC

Sections à synchroniser :
  ✓ Rules
  ✓ NAT
  ✓ Virtual IPs
  ✓ DHCP Server
  ✓ OpenVPN
```

> [!warning] Non synchronisé
> Snort et FRR/OSPF ne sont **pas** couverts par la synchronisation XMLRPC — ils doivent être configurés manuellement sur pfSense-Master **ET** pfSense-Slave.

## 6.7 OSPF via Package FRR

> [!danger] Étape critique — Sans FRR/OSPF, pas d'accès Internet pour les VLANs internes
> Les switchs Distribution ont besoin de recevoir la route `0.0.0.0/0` via OSPF depuis pfSense pour que les PC clients puissent sortir sur Internet. Sans FRR actif, cette route n'est jamais injectée.

### Installation

```
Chemin GUI : System > Package Manager > Available Packages
Rechercher : frr
Installer  : frr
```

### Configuration globale (Services > FRR > Global)

```
Enable FRR  : ✓
Router ID   : 3.3.3.3  (pfSense-Master)
           : 4.4.4.4  (pfSense-Slave)
```

### Configuration OSPF (Services > FRR > OSPF)

```
Enable OSPF : ✓

Interfaces à annoncer :
  LAN1 → Area 0.0.0.0
  LAN2 → Area 0.0.0.0

Redistribute :
  ✓ Connected routes
  ✓ Default route
```

### Fichier frr.conf — pfSense-Master

```
router ospf
 ospf router-id 10.0.0.10
 network 10.0.0.8/29 area 0.0.0.0
 network 10.0.0.32/29 area 0.0.0.0
 redistribute connected
 default-information originate always
```

### Fichier frr.conf — pfSense-Slave

```
router ospf
 ospf router-id 10.0.0.14
 network 10.0.0.16/29 area 0.0.0.0
 network 10.0.0.24/29 area 0.0.0.0
 redistribute connected
 default-information originate always
```

### Vérification après FRR actif

```cisco
Distribution-1#show ip route | include O
! Attendu : O* 0.0.0.0/0 via 10.0.0.10 ou 10.0.0.9
! Cette ligne confirme que les VLANs ont maintenant accès à Internet
```

## 6.8 Snort IDS/IPS

### Installation et configuration globale

```
System > Package Manager > Available Packages > snort > Install

Services > Snort > Global Settings :
  Enable ET Open rules : ✓
  Update Interval      : 12 hours

Services > Snort > Updates > Update Rules
```

### Interfaces surveillées (Master ET Slave — non synchronisé)

```
Services > Snort > Snort Interfaces > Add

Interface WAN1 :
  Enable Block Offenders  : ✓
  Which IP to Block       : Block Both (Src + Dst)
  Kill States             : ✓
  Categories : emerging-threats, exploit, scan, web-attacks

(Répéter pour WAN2 — même configuration)
```

## 6.9 OpenVPN Serveur

### Création PKI (System > Cert. Manager)

```
CAs > Add :
  Nom      : CA_VPN_Computime
  Méthode  : Create internal CA
  Key      : 2048 bits
  Digest   : SHA256
  Lifetime : 3650 jours

Certificates > Add (certificat serveur) :
  Nom  : CERT_VPN_SERVER
  CA   : CA_VPN_Computime
  Type : Server Certificate

Certificates > Add (certificat client) :
  Nom  : CERT_VPN_CLIENT
  CA   : CA_VPN_Computime
  Type : Client Certificate
```

### Serveur OpenVPN (VPN > OpenVPN > Servers > Add)

```
Mode              : Remote Access (SSL/TLS)
Protocol          : UDP
Interface         : WAN1
Local Port        : 1194
TLS Key           : Generate automatically
CA                : CA_VPN_Computime
Server Cert       : CERT_VPN_SERVER
Encryption        : AES-256-GCM
Auth digest       : SHA256
Tunnel Network    : 10.10.10.0/24
Local Network     : 192.168.10.0/24, 192.168.20.0/24,
                    192.168.30.0/24, 192.168.40.0/24, 192.168.50.0/24
DNS Server 1      : 192.168.10.10
```

### Export profil client

```
System > Package Manager > openvpn-client-export > Install
VPN > OpenVPN > Client Export > Télécharger .ovpn
```

---

# 7. Phase 4 — Déploiement des Services Applicatifs

## 7.1 Adressage IP Statique des VMs

| VM | IP | Masque | Passerelle | DNS |
|---|---|---|---|---|
| ADDS+DNS (WinServer 2025) | 192.168.10.10 | /24 | 192.168.10.254 | 127.0.0.1 |
| Server-Web (Ubuntu) | 192.168.10.200 | /24 | 192.168.10.254 | 192.168.10.10 |
| Tomcat+MySQL (Ubuntu) | 192.168.10.20 | /24 | 192.168.10.254 | 192.168.10.10 |
| TrueNAS | 192.168.10.100 | /24 | 192.168.10.254 | 192.168.10.10 |

## 7.2 Windows Server 2025 — Active Directory et DNS

### Promotion AD DS (PowerShell administrateur)


> [!info] Autorisation exécution script sur powershell
> - Ouvrez le menu Démarrer, cherchez **PowerShell**, faites un clic droit dessus et choisissez **Exécuter en tant qu'administrateur**.
> - Tapez la commande suivante pour autoriser l'exécution de vos scripts locaux :   `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`
> - Appuyez sur **O** ou **Y** pour confirmer le changement.

>[!warning] Définir un mot de passe pour le compte Administrateur local
>`net user Administrator !ku0L@dmin`

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools

Install-ADDSForest `
  -DomainName "computime.local" `
  -DomainNetbiosName "COMPUTIME" `
  -InstallDns:$true `
  -SafeModeAdministratorPassword (ConvertTo-SecureString "!ku0L@dmin" -AsPlainText -Force) `
  -Force
```

> [!warning] Redémarrage automatique
> Se reconnecter avec `COMPUTIME\Administrateur` après redémarrage.

### Enregistrements DNS

```powershell
Add-DnsServerPrimaryZone -Name "computime.local" -ZoneFile "computime.local.dns"
Add-DnsServerPrimaryZone -NetworkID "192.168.10.0/24" -ZoneFile "reverse.dns"

Add-DnsServerResourceRecordA -Name "serverweb" -ZoneName "computime.local" -IPv4Address "192.168.10.200" -CreatePtr
Add-DnsServerResourceRecordA -Name "tomcat"    -ZoneName "computime.local" -IPv4Address "192.168.10.20"  -CreatePtr
Add-DnsServerResourceRecordA -Name "nas"       -ZoneName "computime.local" -IPv4Address "192.168.10.100" -CreatePtr
```

### Rôle DHCP

```powershell
Install-WindowsFeature DHCP -IncludeManagementTools

Add-DhcpServerv4Scope -Name "VLAN20-Production" -StartRange 192.168.20.50 -EndRange 192.168.20.200 -SubnetMask 255.255.255.0
Add-DhcpServerv4Scope -Name "VLAN30-Sales"      -StartRange 192.168.30.50 -EndRange 192.168.30.200 -SubnetMask 255.255.255.0
Add-DhcpServerv4Scope -Name "VLAN40-Management" -StartRange 192.168.40.50 -EndRange 192.168.40.200 -SubnetMask 255.255.255.0
Add-DhcpServerv4Scope -Name "VLAN50-Admins"     -StartRange 192.168.50.50 -EndRange 192.168.50.200 -SubnetMask 255.255.255.0

Set-DhcpServerv4OptionValue -ScopeId 192.168.20.0 -Router 192.168.20.254 -DnsServer 192.168.10.10
Set-DhcpServerv4OptionValue -ScopeId 192.168.30.0 -Router 192.168.30.254 -DnsServer 192.168.10.10
Set-DhcpServerv4OptionValue -ScopeId 192.168.40.0 -Router 192.168.40.254 -DnsServer 192.168.10.10
Set-DhcpServerv4OptionValue -ScopeId 192.168.50.0 -Router 192.168.50.254 -DnsServer 192.168.10.10

Add-DhcpServerInDC -DnsName "ADDS-DNS.computime.local" -IPAddress 192.168.10.10
```

> [!danger] Serveur DHCP non autorisé
> `Add-DhcpServerInDC` est obligatoire — sans cette commande, le service DHCP refuse de répondre aux clients même si les scopes sont créés.

## 7.3 Server-Web — Apache (Ubuntu)

### Configuration réseau (Netplan)

```yaml
# /etc/netplan/01-netcfg.yaml
network:
  version: 2
  ethernets:
    eth0:
      addresses: [192.168.10.200/24]
      gateway4: 192.168.10.254
      nameservers:
        addresses: [192.168.10.10]
        search: [computime.local]
```

```bash
sudo netplan apply
sudo apt install apache2 -y
sudo systemctl enable apache2
echo "<h1>Computime - ServerWeb operationnel</h1>" | sudo tee /var/www/html/index.html
```

## 7.4 Tomcat + MySQL (Ubuntu)

```bash
sudo apt install default-jdk tomcat9 mysql-server -y
sudo systemctl enable tomcat9 mysql
sudo mysql_secure_installation
```

```sql
CREATE DATABASE appdb CHARACTER SET utf8mb4;
CREATE USER 'appuser'@'192.168.10.%' IDENTIFIED BY 'StrongPass!2024';
GRANT ALL PRIVILEGES ON appdb.* TO 'appuser'@'192.168.10.%';
FLUSH PRIVILEGES;
```

```bash
# Dans /etc/mysql/mysql.conf.d/mysqld.cnf :
# bind-address = 192.168.10.20
sudo systemctl restart mysql
```

## 7.5 TrueNAS — Intégration Active Directory

```
Network > Interfaces   : IP 192.168.10.100/24 / GW 192.168.10.254
Network > Global Config: DNS 192.168.10.10

Credentials > Directory Services > Active Directory :
  Domain  : computime.local
  Account : Administrateur
  Password: <mot_de_passe_AD>

Sharing > SMB > Add :
  Name : PARTAGE_COMPUTIME
  Path : /mnt/pool1/partage
```

---

# 8. Phase 5 — VPN Distant et Tests de Validation

## 8.1 Configuration des VPCS

```
! --- Access-1 ---
PC-Admin   > ip 192.168.50.20/24 192.168.50.254  > save
Test-Ping  > ip 192.168.10.30/24 192.168.10.254  > save

! --- Access-2 ---
PC-Admin2  > ip 192.168.50.30/24 192.168.50.254  > save
PC1        > ip 192.168.50.30/24 192.168.50.254  > save
PC2        > ip 192.168.20.20/24 192.168.20.254  > save
PC3        > ip 192.168.30.20/24 192.168.30.254  > save
PC4        > ip 192.168.40.30/24 192.168.40.254  > save
```

> [!warning] Clarification nommage schéma
> D'après le schéma v3.1 : **PC-ADMIN (192.168.50.20)** est sur Access-1, **PC1 (192.168.50.30)** est sur Access-2 VLAN 50 (Admin). Le VPCS **Test-Ping (192.168.10.30)** est aussi sur Access-1 en VLAN 10 — utile pour tester la connectivité interne au VLAN Servers sans dépendre des VMs.

## 8.2 Tableau de Validation Globale

| # | Test | Commande | Résultat attendu | Phase |
|---|---|---|---|---|
| 1 | VPN connecté + ping interne | `ping 192.168.10.10` depuis Client1OpenVPN | 5/5 succès | 5 |
| 2 | STP failover — panne lien trunk | `shutdown e0/3` sur Distribution-1 | Convergence < 5s, ≤3 paquets perdus | 1 |
| 3 | VRRP + OSPF failover | Éteindre Distribution-1 | Dist-2 Master tous VLANs, OSPF reconverge | 2 |
| 4 | CARP failover | CARP Maintenance Mode sur pfSense-Master | pfSense-Slave → MASTER, Internet continue | 3 |
| 5 | ACL Sales bloquée vers TrueNAS | `PC3> ping 192.168.10.100` | Timeout — bloqué par ACL_SALES | 2 |
| 6 | ACL Sales OK vers ServerWeb | `PC3> telnet 192.168.10.200 80` | Connexion acceptée (port 80 autorisé) | 2 |
| 7 | Snort IPS actif | `nmap -sS <IP_WAN>` depuis externe | Alerte + IP bloquée dans Snort > Blocked | 3 |
| 8 | DHCP VLAN 30 | `PC3> ip dhcp` puis `show ip` | IP 192.168.30.50-200 obtenue | 4 |

## 8.3 Points Critiques — Rappels

> [!danger] ACL sur image IOU — `eq <port> log`
> Ne jamais combiner `eq <port>` et `log` sur la même ligne ACL sous peine d'erreur `Ambiguous command` même en saisie manuelle. Omettre `log` sur ces lignes spécifiques.

> [!danger] OSPF FRR sur pfSense — indispensable
> Sans FRR actif sur les deux pfSense, les Distribution n'ont aucune route `0.0.0.0/0` et les VLANs internes ne peuvent pas sortir sur Internet.

> [!warning] Native VLAN 40 — cohérence obligatoire
> Vérifier la cohérence sur les 10 interfaces trunk :
> ```cisco
> show interfaces trunk | include Native
> ```
> Toutes doivent afficher `40`.

> [!warning] ip ospf network point-to-point sur Ethernet0/2
> Obligatoire sur Distribution-1 et Distribution-2 pour éviter l'élection DR/BDR inutile sur un lien /30. Vérifier : `show ip ospf neighbor` → état `FULL/-` (tiret).

> [!warning] spanning-tree link-type point-to-point
> Appliquer sur tous les ports trunk ET les ports d'accès avec PortFast pour éviter le mode Shared instable sur les images IOU GNS3.

> [!warning] ip routing sur les Distribution
> Si les routes ne s'affichent pas après chargement de la startup-config, activer manuellement :
> ```cisco
> configure terminal
> ip routing
> write
> ```
