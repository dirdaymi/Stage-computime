# 🛡️ Configuration Globale de l'Architecture Réseau (Computime)

## Table des Matières
1. Plan d'adressage global
2. Création des VLANs
3. Configuration pfSense-Master
4. Configuration pfSense-Slave
5. Configuration Distribution-1
6. Configuration Distribution-2
7. Configuration Access-1
8. Configuration Access-2
9. Configuration OpenVPN Server
10. Configuration des Serveurs
11. Configuration des Clients VPCS
12. Règles Firewall pfSense
13. Vérifications et tests

---

## 1. Plan d'Adressage Global

### Liens WAN (ISP)
| Lien | Réseau | ISP | pfSense | Interface GNS3 pfSense |
| :--- | :--- | :--- | :--- | :--- |
| ISP1 → pfSense-Master (WAN1) | 172.16.0.0/30 | .1 | .2 | `eth0` |
| ISP1 → pfSense-Slave (WAN1) | 172.16.0.12/30 | .13 | .14 | `eth2` |
| ISP2 → pfSense-Master (WAN2) | 172.16.0.16/30 | .17 | .18 | `eth2` |
| ISP2 → pfSense-Slave (WAN2) | 172.16.0.4/30 | .5 | .6 | `eth0` |

### Lien CARP Sync entre pfSense
| Lien | Réseau | pfSense-Master | pfSense-Slave | Interface GNS3 |
| :--- | :--- | :--- | :--- | :--- |
| CARP Sync | 172.16.0.8/30 | .9 | .10 | `eth1` |

### Liens LAN (pfSense → Distribution)
| Lien | Réseau | pfSense | Distribution |
| :--- | :--- | :--- | :--- |
| pfSense-Master → Dist-1 | 10.0.0.8/30 | .10 | .9 |
| pfSense-Master → Dist-2 | 10.0.0.16/30 | .18 | .17 |
| pfSense-Slave → Dist-1 | 10.0.0.20/30 | .22 | .21 |
| pfSense-Slave → Dist-2 | 10.0.0.12/30 | .14 | .13 |

### Lien OSPF inter-Distribution
| Lien | Réseau | Distribution-1 | Distribution-2 |
| :--- | :--- | :--- | :--- |
| OSPF Area 0 | 10.0.0.0/30 | .1 | .2 |

### SVIs et VRRP (VLANs)
| VLAN | Nom | Dist-1 SVI | Dist-2 SVI | VRRP VIP (.254) | Priorité D1 | Priorité D2 | Master VRRP |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **10** | Servers | 192.168.10.253/24 | 192.168.10.252/24 | 192.168.10.254 | **150** | 100 | Dist-1 |
| **20** | Production | 192.168.20.253/24 | 192.168.20.252/24 | 192.168.20.254 | **150** | 100 | Dist-1 |
| **30** | Sales | 192.168.30.253/24 | 192.168.30.252/24 | 192.168.30.254 | 100 | **150** | Dist-2 |
| **40** | Management | 192.168.40.253/24 | 192.168.40.252/24 | 192.168.40.254 | 100 | **150** | Dist-2 |
| **50** | Admins | 192.168.50.253/24 | 192.168.50.252/24 | 192.168.50.254 | **150** | 100 | Dist-1 |

### Serveurs (VLAN 10 — 192.168.10.0/24)
| Serveur | IP | Passerelle |
| :--- | :--- | :--- |
| ServerWeb | 192.168.10.200 | 192.168.10.254 |
| ADDS+DNS | 192.168.10.10 | 192.168.10.254 |
| Tomcat+MySQL | 192.168.10.20 | 192.168.10.254 |
| TrueNAS | 192.168.10.100 | 192.168.10.254 |

### Clients
| Client | IP | VLAN | Passerelle |
| :--- | :--- | :--- | :--- |
| PC-Admin | 192.168.50.20 | VLAN 50 | 192.168.50.254 |
| PC-Admin2 | 192.168.50.30 | VLAN 50 | 192.168.50.254 |
| PC1 | 192.168.20.20 | VLAN 20 | 192.168.20.254 |
| PC2 | 192.168.20.30 | VLAN 20 | 192.168.20.254 |
| PC3 | 192.168.30.20 | VLAN 30 | 192.168.30.254 |
| PC4 | 192.168.40.30 | VLAN 40 | 192.168.40.254 |

### VPN
| Tunnel | Réseau |
| :--- | :--- |
| OpenVPN | 10.10.10.0/24 |

---

## 2. VLANs (À configurer sur les 4 Switchs)
```cisco
vlan 10
 name servers
vlan 20
 name production
vlan 30
 name sales
vlan 40
 name management
vlan 50
 name admins
````

## 3. Configuration pfSense-Master

_(Via interface web GUI)_

### 3.1. Interfaces

- **WAN1 (`eth0`) :** 172.16.0.2/30 (GW: 172.16.0.1)
    
- **WAN2 (`eth2`) :** 172.16.0.18/30 (GW: 172.16.0.17)
    
- **SYNC (`eth1`) :** 172.16.0.9/30
    
- **LAN1 (`eth3`) :** 10.0.0.10/30 (Vers Dist-1)
    
- **LAN2 (`eth4`) :** 10.0.0.18/30 (Vers Dist-2)
    

### 3.2. Configuration CARP (Haute Disponibilité)

**System → High Availability Sync**

- Synchronize Config to IP : `172.16.0.10` (IP SYNC du Slave)
    
- Cocher toutes les options : States, Rules, NAT, DHCP, VPN.
    

**CARP VIPs (Firewall → Virtual IPs)**

- VIP WAN1 : `172.16.0.15/30` (VHID 1, Adv Base: 1)
    
- VIP WAN2 : `172.16.0.19/30` (VHID 2, Adv Base: 1)
    
- VIP LAN1 : `10.0.0.11/30` (VHID 3, Adv Base: 1)
    
- VIP LAN2 : `10.0.0.19/30` (VHID 4, Adv Base: 1)
    

### 3.3. Gateway Groups (Multi-WAN)

**System → Routing → Gateway Groups**

- Nom : `FAILOVER_GW`
    
- Member : WAN1_GW (Tier 1), WAN2_GW (Tier 2)
    

### 3.4. Routage statique (Vers les LANs)

**System → Routing → Static Routes**

- Réseaux LAN : `192.168.10.0/24`, `192.168.20.0/24`, `192.168.30.0/24`, `192.168.40.0/24`, `192.168.50.0/24`
    
- Réseau OSPF : `10.0.0.0/30`
    
- Gateway principale : `10.0.0.9` (Distribution-1).
    
    _(Dupliquer avec une distance administrative supérieure vers 10.0.0.17 pour la redondance Distribution-2)._
    

### 3.5. NAT (Sortie Internet)

**Firewall → NAT → Outbound → Mode : Hybrid**

- Créer des règles de translation (Interface Address) sur l'interface WAN1 et WAN2 pour les réseaux sources `192.168.10.0/24` jusqu'à `192.168.50.0/24`.
    

## 4. Configuration pfSense-Slave

### 4.1. Interfaces

- **WAN1 (`eth2`) :** 172.16.0.14/30 (GW: 172.16.0.13)
    
- **WAN2 (`eth0`) :** 172.16.0.6/30 (GW: 172.16.0.5)
    
- **SYNC (`eth1`) :** 172.16.0.10/30
    
- **LAN1 (`eth4`) :** 10.0.0.22/30 (Vers Dist-1)
    
- **LAN2 (`eth3`) :** 10.0.0.14/30 (Vers Dist-2)
    

### 4.2. CARP Slave

- **System → High Availability Sync :** Le pfSense-Slave reçoit la config du Master. Ses VIPs CARP auront automatiquement une Advertisement Base de 100 (Backup).
    

## 5. Configuration Distribution-1

### 5.1. Base & Interfaces Routées L3

Cisco CLI

```
hostname Distribution-1
ip routing
no cdp run

! Vers pfSense-Master
interface Ethernet0/0
 no switchport
 ip address 10.0.0.9 255.255.255.252
 ip ospf 10 area 0
 no shutdown

! Vers pfSense-Slave
interface Ethernet0/1
 no switchport
 ip address 10.0.0.21 255.255.255.252
 ip ospf 10 area 0
 no shutdown

! Lien OSPF inter-Distribution
interface Ethernet0/2
 no switchport
 ip address 10.0.0.1 255.255.255.252
 ip ospf 10 area 0
 no shutdown
```

### 5.2. SVIs (Passerelles) & VRRP

Cisco CLI

```
! VLAN 10 (Master Pr:150)
interface Vlan10
 ip address 192.168.10.253 255.255.255.0
 ip helper-address 192.168.10.10
 vrrp 10 ip 192.168.10.254
 vrrp 10 priority 150
 vrrp 10 preempt
 no shutdown

! VLAN 20 (Master Pr:150)
interface Vlan20
 ip address 192.168.20.253 255.255.255.0
 ip helper-address 192.168.10.10
 vrrp 20 ip 192.168.20.254
 vrrp 20 priority 150
 vrrp 20 preempt
 no shutdown

! VLAN 30 (Backup Pr:100)
interface Vlan30
 ip address 192.168.30.253 255.255.255.0
 ip helper-address 192.168.10.10
 vrrp 30 ip 192.168.30.254
 vrrp 30 priority 100
 vrrp 30 preempt
 no shutdown

! VLAN 40 (Backup Pr:100)
interface Vlan40
 ip address 192.168.40.253 255.255.255.0
 ip helper-address 192.168.10.10
 vrrp 40 ip 192.168.40.254
 vrrp 40 priority 100
 vrrp 40 preempt
 no shutdown

! VLAN 50 Admins (Master Pr:150)
interface Vlan50
 ip address 192.168.50.253 255.255.255.0
 ip helper-address 192.168.10.10
 vrrp 50 ip 192.168.50.254
 vrrp 50 priority 150
 vrrp 50 preempt
 no shutdown
```

### 5.3. Routage OSPF & Routes Statiques

Cisco CLI

```
router ospf 10
 router-id 1.1.1.1
 network 10.0.0.8 0.0.0.3 area 0
 network 10.0.0.20 0.0.0.3 area 0
 network 10.0.0.0 0.0.0.3 area 0
 network 192.168.10.0 0.0.0.255 area 0
 network 192.168.20.0 0.0.0.255 area 0
 network 192.168.30.0 0.0.0.255 area 0
 network 192.168.40.0 0.0.0.255 area 0
 network 192.168.50.0 0.0.0.255 area 0
 passive-interface default
 no passive-interface Ethernet0/0
 no passive-interface Ethernet0/1
 no passive-interface Ethernet0/2
 default-information originate
exit

ip route 0.0.0.0 0.0.0.0 10.0.0.10
ip route 0.0.0.0 0.0.0.0 10.0.0.22 10
```

### 5.4. Trunks & Spanning-Tree

Cisco CLI

```
! Trunk vers Access-1
interface Ethernet0/3
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 40
 switchport trunk allowed vlan 10,20,30,40,50
 no shutdown

! Trunk vers Access-2
interface Ethernet1/0
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 40
 switchport trunk allowed vlan 10,20,30,40,50
 no shutdown

! STP Load Balancing
spanning-tree mode rapid-pvst
spanning-tree vlan 10,20,50 priority 4096
spanning-tree vlan 30,40 priority 8192
```

## 6. Configuration Distribution-2

### 6.1. Base & Interfaces Routées L3

Cisco CLI

```
hostname Distribution-2
ip routing
no cdp run

! Vers pfSense-Master
interface Ethernet0/1
 no switchport
 ip address 10.0.0.17 255.255.255.252
 ip ospf 10 area 0
 no shutdown

! Vers pfSense-Slave
interface Ethernet0/0
 no switchport
 ip address 10.0.0.13 255.255.255.252
 ip ospf 10 area 0
 no shutdown

! Lien OSPF inter-Distribution
interface Ethernet0/2
 no switchport
 ip address 10.0.0.2 255.255.255.252
 ip ospf 10 area 0
 no shutdown
```

### 6.2. SVIs (Passerelles) & VRRP

Cisco CLI

```
! VLAN 10 (Backup Pr:100)
interface Vlan10
 ip address 192.168.10.252 255.255.255.0
 ip helper-address 192.168.10.10
 vrrp 10 ip 192.168.10.254
 vrrp 10 priority 100
 vrrp 10 preempt
 no shutdown

! VLAN 20 (Backup Pr:100)
interface Vlan20
 ip address 192.168.20.252 255.255.255.0
 ip helper-address 192.168.10.10
 vrrp 20 ip 192.168.20.254
 vrrp 20 priority 100
 vrrp 20 preempt
 no shutdown

! VLAN 30 (Master Pr:150)
interface Vlan30
 ip address 192.168.30.252 255.255.255.0
 ip helper-address 192.168.10.10
 vrrp 30 ip 192.168.30.254
 vrrp 30 priority 150
 vrrp 30 preempt
 no shutdown

! VLAN 40 (Master Pr:150)
interface Vlan40
 ip address 192.168.40.252 255.255.255.0
 ip helper-address 192.168.10.10
 vrrp 40 ip 192.168.40.254
 vrrp 40 priority 150
 vrrp 40 preempt
 no shutdown

! VLAN 50 (Backup Pr:100)
interface Vlan50
 ip address 192.168.50.252 255.255.255.0
 ip helper-address 192.168.10.10
 vrrp 50 ip 192.168.50.254
 vrrp 50 priority 100
 vrrp 50 preempt
 no shutdown
```

### 6.3. Routage OSPF & Routes Statiques

Cisco CLI

```
router ospf 10
 router-id 2.2.2.2
 network 10.0.0.16 0.0.0.3 area 0
 network 10.0.0.12 0.0.0.3 area 0
 network 10.0.0.0 0.0.0.3 area 0
 network 192.168.10.0 0.0.0.255 area 0
 network 192.168.20.0 0.0.0.255 area 0
 network 192.168.30.0 0.0.0.255 area 0
 network 192.168.40.0 0.0.0.255 area 0
 network 192.168.50.0 0.0.0.255 area 0
 passive-interface default
 no passive-interface Ethernet0/0
 no passive-interface Ethernet0/1
 no passive-interface Ethernet0/2
 default-information originate
exit

ip route 0.0.0.0 0.0.0.0 10.0.0.18
ip route 0.0.0.0 0.0.0.0 10.0.0.14 10
```

### 6.4. Trunks & Spanning-Tree

Cisco CLI

```
! Trunk vers Access-2
interface Ethernet0/3
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 40
 switchport trunk allowed vlan 10,20,30,40,50
 no shutdown

! Trunk vers Access-1
interface Ethernet1/0
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 40
 switchport trunk allowed vlan 10,20,30,40,50
 no shutdown

! STP Load Balancing
spanning-tree mode rapid-pvst
spanning-tree vlan 30,40 priority 4096
spanning-tree vlan 10,20,50 priority 8192
```

## 7. Configuration Access-1

Cisco CLI

```
hostname Access-1

! --- Trunks L2 ---
interface range Ethernet0/0-2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 40
 switchport trunk allowed vlan 10,20,30,40,50
 no shutdown

! --- Ports Serveurs (VLAN 10) ---
! Et0/3: SrvWeb | Et1/0: ADDS | Et1/1: Tomcat | Et1/2: TrueNAS
interface range Ethernet0/3, Ethernet1/0-2
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 no shutdown

! STP
spanning-tree mode rapid-pvst
```

## 8. Configuration Access-2

Cisco CLI

```
hostname Access-2

! --- Trunks L2 ---
interface range Ethernet0/0-2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 40
 switchport trunk allowed vlan 10,20,30,40,50
 no shutdown

! --- Ports Clients ---
! Admins (VLAN 50)
interface range Ethernet0/3, Ethernet1/0
 switchport mode access
 switchport access vlan 50
 spanning-tree portfast
 no shutdown

! Production (VLAN 20)
interface range Ethernet1/1-2
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
 no shutdown

! Sales (VLAN 30)
interface Ethernet1/3
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
 no shutdown

! Management (VLAN 40)
interface Ethernet2/0
 switchport mode access
 switchport access vlan 40
 spanning-tree portfast
 no shutdown

! STP
spanning-tree mode rapid-pvst
```

## 9. Configuration OpenVPN Server (pfSense)

### 9.1. CA et Certificats (System → Cert. Manager)

1. Créer une CA (`CA_VPN`, Internal, SHA256, 2048 bits).
    
2. Créer un Certificat Serveur (`CERT_VPN_SERVER`, Type: Server).
    
3. Créer un Certificat Client (`CERT_VPN_CLIENT`, Type: Client).
    

### 9.2. Paramètres du Tunnel

- Mode: Remote Access (SSL/TLS) / UDP / tun / Port 1194.
    
- Tunnel Network: `10.10.10.0/24`.
    
- Local Networks: `192.168.10.0/24, 192.168.20.0/24, 192.168.30.0/24, 192.168.40.0/24, 192.168.50.0/24`.
    
- Redirect Gateway: Activé (Force all traffic).
    
- DNS: `192.168.10.10` (ADDS+DNS).
    

## 10. Configuration des Serveurs

- **ServerWeb (.200)** / **Tomcat (.20)** : Config IP via Netplan, Gateway `192.168.10.254`, DNS `192.168.10.10`.
    
- **ADDS+DNS (.10)** : Fixation IP PowerShell, promotion contrôleur de domaine `computime.local`, ajout des enregistrements `A`.
    
- **TrueNAS (.100)** : IP Fixe via WebUI, partage SMB associé au domaine.
    

## 11. Configuration des Clients VPCS

Bash

```
# PC-Admin & PC-Admin2 (VLAN 50)
ip 192.168.50.20 255.255.255.0 192.168.50.254
ip 192.168.50.30 255.255.255.0 192.168.50.254

# PC1 & PC2 (VLAN 20)
ip 192.168.20.20 255.255.255.0 192.168.20.254
ip 192.168.20.30 255.255.255.0 192.168.20.254

# PC3 (VLAN 30)
ip 192.168.30.20 255.255.255.0 192.168.30.254

# PC4 (VLAN 40)
ip 192.168.40.30 255.255.255.0 192.168.40.254
```

## 12. Règles Firewall pfSense

### 12.1. LAN → WAN (Sortie Internet)

- Créer une règle **Pass** par VLAN (Source: Réseau du VLAN, Dest: Any, Gateway: `FAILOVER_GW`).
    

### 12.2. Règles Inter-VLANs (Defense in Depth)

- **VLAN 50 (Admins)** → Any : Protocol Any, Action `Pass`.
    
- **VLAN 40 (Management)** → Any : Protocol Any, Action `Pass`.
    
- **VLAN 30 (Sales)** → VLAN 10 (SrvWeb `192.168.10.200`) : Protocol TCP (80, 443), Action `Pass`.
    
- **VLAN 20 (Production)** → VLAN 10 (Tomcat/DB) : Protocol TCP (8080, 3306), Action `Pass`.
    
- **Règle Finale (Drop ALL)** : Dest `192.168.0.0/16`, Action `Block`.
    

## 13. Vérifications et Tests

### 13.1. Tests L3 et Haute Disponibilité

- Sur Distribution-1 : `show vrrp brief` (Doit être Master pour 10, 20, 50).
    
- Sur Distribution-2 : `show vrrp brief` (Doit être Master pour 30, 40).
    
- Sur pfSense : **Status → CARP** (Vérifier rôles MASTER/BACKUP).
    

### 13.2. Tests de Sécurité (VPCS)

- Depuis PC3 : `ping 192.168.10.100` (Doit échouer, bloqué par Firewall/ACL).
    
- Depuis PC-Admin : `ping 192.168.10.100` (Doit réussir).
    
- Débrancher ISP1, vérifier le maintien du ping `8.8.8.8` (Failover Gateway).