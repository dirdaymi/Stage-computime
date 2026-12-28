# Configuration Globale de l'Architecture Réseau  

---

## Table des Matières

1. [Plan d'adressage global](https://claude.ai/chat/5cb83236-6409-42aa-8fc8-768122a80d4a#1-plan-dadressage-global "https://claude.ai/chat/5cb83236-6409-42aa-8fc8-768122a80d4a#1-plan-dadressage-global")
2. [VLANs](https://claude.ai/chat/5cb83236-6409-42aa-8fc8-768122a80d4a#2-vlans "https://claude.ai/chat/5cb83236-6409-42aa-8fc8-768122a80d4a#2-vlans")
3. [Configuration Pfsense1 (Master)](https://claude.ai/chat/5cb83236-6409-42aa-8fc8-768122a80d4a#3-configuration-pfsense1-master "https://claude.ai/chat/5cb83236-6409-42aa-8fc8-768122a80d4a#3-configuration-pfsense1-master")
4. [Configuration Pfsense2 (Slave)](https://claude.ai/chat/5cb83236-6409-42aa-8fc8-768122a80d4a#4-configuration-pfsense2-slave "https://claude.ai/chat/5cb83236-6409-42aa-8fc8-768122a80d4a#4-configuration-pfsense2-slave")
5. [Configuration Distribution1](https://claude.ai/chat/5cb83236-6409-42aa-8fc8-768122a80d4a#5-configuration-distribution1 "https://claude.ai/chat/5cb83236-6409-42aa-8fc8-768122a80d4a#5-configuration-distribution1")
6. [Configuration Distribution2](https://claude.ai/chat/5cb83236-6409-42aa-8fc8-768122a80d4a#6-configuration-distribution2 "https://claude.ai/chat/5cb83236-6409-42aa-8fc8-768122a80d4a#6-configuration-distribution2")
7. [Configuration Access1](https://claude.ai/chat/5cb83236-6409-42aa-8fc8-768122a80d4a#7-configuration-access1 "https://claude.ai/chat/5cb83236-6409-42aa-8fc8-768122a80d4a#7-configuration-access1")
8. [Configuration Access2](https://claude.ai/chat/5cb83236-6409-42aa-8fc8-768122a80d4a#8-configuration-access2 "https://claude.ai/chat/5cb83236-6409-42aa-8fc8-768122a80d4a#8-configuration-access2")
9. [Configuration OpenVPN Server (Pfsense)](https://claude.ai/chat/5cb83236-6409-42aa-8fc8-768122a80d4a#9-configuration-openvpn-server-pfsense "https://claude.ai/chat/5cb83236-6409-42aa-8fc8-768122a80d4a#9-configuration-openvpn-server-pfsense")
10. [Configuration des Serveurs](https://claude.ai/chat/5cb83236-6409-42aa-8fc8-768122a80d4a#10-configuration-des-serveurs "https://claude.ai/chat/5cb83236-6409-42aa-8fc8-768122a80d4a#10-configuration-des-serveurs")
11. [Configuration des Clients VPCS](https://claude.ai/chat/5cb83236-6409-42aa-8fc8-768122a80d4a#11-configuration-des-clients-vpcs "https://claude.ai/chat/5cb83236-6409-42aa-8fc8-768122a80d4a#11-configuration-des-clients-vpcs")
12. [Règles Firewall Pfsense](https://claude.ai/chat/5cb83236-6409-42aa-8fc8-768122a80d4a#12-r%C3%A8gles-firewall-pfsense "https://claude.ai/chat/5cb83236-6409-42aa-8fc8-768122a80d4a#12-r%C3%A8gles-firewall-pfsense")
13. [Vérifications et tests](https://claude.ai/chat/5cb83236-6409-42aa-8fc8-768122a80d4a#13-v%C3%A9rifications-et-tests "https://claude.ai/chat/5cb83236-6409-42aa-8fc8-768122a80d4a#13-v%C3%A9rifications-et-tests")

---

## 1. Plan d'Adressage Global

![[Pasted image 20260722163640.png]]
### Liens WAN (ISP)



|Lien|Réseau|ISP1|Pfsense|
|---|---|---|---|
|ISP1 → Pfsense1 WAN1|[172.16.0.0/30](http://172.16.0.0/30 "http://172.16.0.0/30")|.2|.1|
|ISP1 → Pfsense2 WAN1|[172.16.0.12/30](http://172.16.0.12/30 "http://172.16.0.12/30")|.14|.13|
|ISP2 → Pfsense1 WAN2|[172.16.0.16/30](http://172.16.0.16/30 "http://172.16.0.16/30")|.18|.17|
|ISP2 → Pfsense2 WAN2|[172.16.0.4/30](http://172.16.0.4/30 "http://172.16.0.4/30")|.6|.5|

### Lien CARP Sync entre Pfsense

__

|Lien|Réseau|Pfsense1|Pfsense2|
|---|---|---|---|
|CARP Sync|[172.16.0.8/30](http://172.16.0.8/30 "http://172.16.0.8/30")|.9|.10|

### Liens LAN (Pfsense → Distribution)

__

|Lien|Réseau|Pfsense|Distribution|
|---|---|---|---|
|Pfsense1 → Distribution1|[10.0.0.8/30](http://10.0.0.8/30 "http://10.0.0.8/30")|.10|.9|
|Pfsense1 → Distribution2|[10.0.0.16/30](http://10.0.0.16/30 "http://10.0.0.16/30")|.18|.17|
|Pfsense2 → Distribution1|[10.0.0.20/30](http://10.0.0.20/30 "http://10.0.0.20/30")|.22|.21|
|Pfsense2 → Distribution2|[10.0.0.12/30](http://10.0.0.12/30 "http://10.0.0.12/30")|.14|.13|

### Lien OSPF inter-Distribution

__

|Lien|Réseau|Distribution1|Distribution2|
|---|---|---|---|
|OSPF Area 0|[10.0.0.0/30](http://10.0.0.0/30 "http://10.0.0.0/30")|.1|.2|

### SVIs et VRRP (VLANs)

__

|VLAN|Nom|Distribution1 SVI|Distribution2 SVI|VRRP VIP|Priorité D1|Priorité D2|
|---|---|---|---|---|---|---|
|VLAN 10|servers|[192.168.10.253/24](http://192.168.10.253/24 "http://192.168.10.253/24")|[192.168.10.252/24](http://192.168.10.252/24 "http://192.168.10.252/24")|192.168.10.254|100|150|
|VLAN 20|production|[192.168.20.253/24](http://192.168.20.253/24 "http://192.168.20.253/24")|[192.168.20.252/24](http://192.168.20.252/24 "http://192.168.20.252/24")|192.168.20.254|100|150|
|VLAN 30|sales|[192.168.30.253/24](http://192.168.30.253/24 "http://192.168.30.253/24")|[192.168.30.252/24](http://192.168.30.252/24 "http://192.168.30.252/24")|192.168.30.254|150|100|
|VLAN 40|management|[192.168.40.253/24](http://192.168.40.253/24 "http://192.168.40.253/24")|[192.168.40.252/24](http://192.168.40.252/24 "http://192.168.40.252/24")|192.168.40.254|100|150|

> **Note VRRP** : Distribution2 est Master pour VLAN10, VLAN20, VLAN40 (Pr:150). Distribution1 est Master pour VLAN30 (Pr:150).

### Serveurs (VLAN 10 — [192.168.10.0/24](http://192.168.10.0/24 "http://192.168.10.0/24"))

__

|Serveur|IP|Passerelle|
|---|---|---|
|ServerWeb|192.168.10.200|192.168.10.254|
|ADDS+DNS|192.168.10.10|192.168.10.254|
|Tomcat+MySQL|192.168.10.20|192.168.10.254|
|TrueNAS|192.168.10.100|192.168.10.254|

### Clients

__

|Client|IP|VLAN|Passerelle|
|---|---|---|---|
|PC1|192.168.30.10|VLAN 30|192.168.30.254|
|PC2|192.168.40.10|VLAN 40|192.168.40.254|
|PC3|192.168.30.20|VLAN 30|192.168.30.254|
|PC4|(sous PC3)|VLAN 30|192.168.30.254|

### VPN

__

|Tunnel|Réseau|
|---|---|
|OpenVPN|[10.10.10.0/24](http://10.10.10.0/24 "http://10.10.10.0/24")|

---

## 2. VLANs

```
vlan 10  name servers
vlan 20  name production
vlan 30  name sales
vlan 40  name management
```

---

## 3. Configuration Pfsense1 (Master)

> Pfsense utilise une interface web (GUI). Les configurations ci-dessous correspondent aux sections **Interfaces**, **Firewall**, **CARP**, **OSPF (via FRR)** et **OpenVPN**.

### 3.1 Interfaces

#### WAN1 (vers ISP1)

```
Interface : WAN1
IP        : 172.16.0.1/30
Gateway   : 172.16.0.2
```

#### WAN2 (vers ISP2)

```
Interface : WAN2
IP        : 172.16.0.17/30
Gateway   : 172.16.0.18
```

#### SYNC (CARP Sync avec Pfsense2)

```
Interface : SYNC
IP        : 172.16.0.9/30
```

#### LAN1 (vers Distribution1)

```
Interface : LAN1
IP        : 10.0.0.10/30
```

#### LAN2 (vers Distribution2)

```
Interface : LAN2
IP        : 10.0.0.18/30
```

### 3.2 Configuration CARP (Haute Disponibilité)

```
System → High Availability Sync

Synchronize Config to IP : 172.16.0.10    ← IP Pfsense2 sur lien SYNC
Remote System Username    : admin
Remote System Password    : <mot_de_passe>

Synchronize States        : ✓ activé
Synchronize Rules         : ✓ activé
Synchronize NAT           : ✓ activé
Synchronize DHCP          : ✓ activé
Synchronize VPN           : ✓ activé

# CARP VIPs (Firewall → Virtual IPs)
VIP WAN1  : 172.16.0.15/30  VHID 1  Password: carp_secret  Advertisement Base: 1
VIP WAN2  : 172.16.0.19/30  VHID 2  Password: carp_secret  Advertisement Base: 1
VIP LAN1  : 10.0.0.11/30   VHID 3  Password: carp_secret
VIP LAN2  : 10.0.0.19/30   VHID 4  Password: carp_secret
```

### 3.3 Gateway Groups (Multi-WAN)

```
System → Routing → Gateway Groups

Nom          : FAILOVER_GW
Member       : WAN1_GW  Tier 1
               WAN2_GW  Tier 2
Trigger Level: Packet Loss or High Latency
Description  : Basculement ISP1 → ISP2
```

### 3.4 Routage statique (vers LAN)

```
System → Routing → Static Routes

Réseau : 192.168.10.0/24   Gateway : 10.0.0.9   (Distribution1 LAN1)
Réseau : 192.168.20.0/24   Gateway : 10.0.0.9
Réseau : 192.168.30.0/24   Gateway : 10.0.0.9
Réseau : 192.168.40.0/24   Gateway : 10.0.0.9
Réseau : 10.0.0.0/30       Gateway : 10.0.0.9   (lien OSPF inter-distrib)
Réseau : 192.168.10.0/24   Gateway : 10.0.0.17  (Distribution2 LAN2 — redondance)
```

> En production, on peut utiliser FRR/OSPF sur Pfsense pour apprendre dynamiquement les routes.

### 3.5 NAT (Sortie Internet)

```
Firewall → NAT → Outbound → Mode : Hybrid

Règle 1 :
  Interface   : WAN1
  Source      : 192.168.10.0/24
  Translation : Interface Address (IP WAN1)

Règle 2 :
  Interface   : WAN1
  Source      : 192.168.20.0/24
  Translation : Interface Address

Règle 3 :
  Interface   : WAN1
  Source      : 192.168.30.0/24
  Translation : Interface Address

Règle 4 :
  Interface   : WAN1
  Source      : 192.168.40.0/24
  Translation : Interface Address

(Dupliquer toutes les règles pour WAN2)
```

---

## 4. Configuration Pfsense2 (Slave)

### 4.1 Interfaces

```
WAN1 : 172.16.0.13/30  Gateway : 172.16.0.14
WAN2 : 172.16.0.5/30   Gateway : 172.16.0.6
SYNC : 172.16.0.10/30
LAN1 : 10.0.0.22/30    (vers Distribution1)
LAN2 : 10.0.0.14/30    (vers Distribution2)
```

### 4.2 CARP Slave

```
System → High Availability Sync
  → Pfsense2 est Slave : il reçoit la config depuis Pfsense1
  → Les VIPs CARP ont Advertisement Base: 100 (plus élevé = moins prioritaire)
  → En cas de panne du Master, Pfsense2 prend les VIPs automatiquement
```

> La configuration Pfsense2 est synchronisée automatiquement depuis Pfsense1 via le lien SYNC [172.16.0.8/30](http://172.16.0.8/30 "http://172.16.0.8/30").

---

## 5. Configuration Distribution1

> Switch L3 (Cisco IOS ou compatible)

### 5.1 Configuration de base

```cisco
hostname Distribution1
!
ip routing
!
! Désactiver CDP sur les ports non-trunk si besoin
no cdp run
```

### 5.2 VLANs

```cisco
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
```

### 5.3 Interfaces Routed (vers Pfsense)

```cisco
! Vers Pfsense1 (LAN1)
interface GigabitEthernet0/0
 no switchport
 ip address 10.0.0.9 255.255.255.252
 ip ospf 10 area 0
 no shutdown
!
! Vers Pfsense2 (LAN2)
interface GigabitEthernet0/1
 no switchport
 ip address 10.0.0.21 255.255.255.252
 ip ospf 10 area 0
 no shutdown
```

### 5.4 Interface OSPF inter-Distribution

```cisco
interface GigabitEthernet0/2
 no switchport
 ip address 10.0.0.1 255.255.255.252
 ip ospf 10 area 0
 no shutdown
```

### 5.5 SVIs (Interface VLAN)

```cisco
interface Vlan10
 ip address 192.168.10.253 255.255.255.0
 ip helper-address 192.168.10.10    ! DHCP relay vers ADDS+DNS
 no shutdown
!
interface Vlan20
 ip address 192.168.20.253 255.255.255.0
 ip helper-address 192.168.10.10
 no shutdown
!
interface Vlan30
 ip address 192.168.30.253 255.255.255.0
 ip helper-address 192.168.10.10
 no shutdown
!
interface Vlan40
 ip address 192.168.40.253 255.255.255.0
 ip helper-address 192.168.10.10
 no shutdown
```

### 5.6 VRRP

```cisco
! VLAN 10 — Distribution2 Master (Pr:150), Distribution1 Backup (Pr:100)
interface Vlan10
 vrrp 10 ip 192.168.10.254
 vrrp 10 priority 100
 vrrp 10 preempt
!
! VLAN 20 — Distribution2 Master
interface Vlan20
 vrrp 20 ip 192.168.20.254
 vrrp 20 priority 100
 vrrp 20 preempt
!
! VLAN 30 — Distribution1 Master (Pr:150)
interface Vlan30
 vrrp 30 ip 192.168.30.254
 vrrp 30 priority 150
 vrrp 30 preempt
!
! VLAN 40 — Distribution2 Master
interface Vlan40
 vrrp 40 ip 192.168.40.254
 vrrp 40 priority 100
 vrrp 40 preempt
```

### 5.7 OSPF

```cisco
router ospf 10
 router-id 1.1.1.1
 network 10.0.0.8 0.0.0.3 area 0
 network 10.0.0.16 0.0.0.3 area 0
 network 10.0.0.0 0.0.0.3 area 0
 network 192.168.10.0 0.0.0.255 area 0
 network 192.168.20.0 0.0.0.255 area 0
 network 192.168.30.0 0.0.0.255 area 0
 network 192.168.40.0 0.0.0.255 area 0
 passive-interface Vlan10
 passive-interface Vlan20
 passive-interface Vlan30
 passive-interface Vlan40
 default-information originate
```

### 5.8 Trunks vers Access1 et Access2

```cisco
! Trunk vers Access1
interface GigabitEthernet1/0
 switchport mode trunk
 switchport trunk encapsulation dot1q
 switchport trunk allowed vlan 10,20,30,40
 no shutdown
!
! Trunk vers Access2 (redondance inter-distribution)
interface GigabitEthernet1/1
 switchport mode trunk
 switchport trunk encapsulation dot1q
 switchport trunk allowed vlan 10,20,30,40
 no shutdown
```

### 5.9 Route par défaut

```cisco
ip route 0.0.0.0 0.0.0.0 10.0.0.10     ! via Pfsense1
ip route 0.0.0.0 0.0.0.0 10.0.0.22 10  ! via Pfsense2 (backup, distance 10)
```

---

## 6. Configuration Distribution2

> Configuration symétrique à Distribution1 avec priorités VRRP inversées.

### 6.1 Configuration de base

```cisco
hostname Distribution2
ip routing
```

### 6.2 VLANs

```cisco
vlan 10
 name servers
vlan 20
 name production
vlan 30
 name sales
vlan 40
 name management
```

### 6.3 Interfaces Routed

```cisco
! Vers Pfsense1
interface GigabitEthernet0/0
 no switchport
 ip address 10.0.0.17 255.255.255.252
 ip ospf 10 area 0
 no shutdown
!
! Vers Pfsense2
interface GigabitEthernet0/1
 no switchport
 ip address 10.0.0.13 255.255.255.252
 ip ospf 10 area 0
 no shutdown
!
! Lien OSPF inter-Distribution
interface GigabitEthernet0/2
 no switchport
 ip address 10.0.0.2 255.255.255.252
 ip ospf 10 area 0
 no shutdown
```

### 6.4 SVIs

```cisco
interface Vlan10
 ip address 192.168.10.252 255.255.255.0
 ip helper-address 192.168.10.10
 no shutdown
!
interface Vlan20
 ip address 192.168.20.252 255.255.255.0
 ip helper-address 192.168.10.10
 no shutdown
!
interface Vlan30
 ip address 192.168.30.252 255.255.255.0
 ip helper-address 192.168.10.10
 no shutdown
!
interface Vlan40
 ip address 192.168.40.252 255.255.255.0
 ip helper-address 192.168.10.10
 no shutdown
```

### 6.5 VRRP

```cisco
! VLAN 10 — Distribution2 Master (Pr:150)
interface Vlan10
 vrrp 10 ip 192.168.10.254
 vrrp 10 priority 150
 vrrp 10 preempt
!
! VLAN 20 — Distribution2 Master (Pr:150)
interface Vlan20
 vrrp 20 ip 192.168.20.254
 vrrp 20 priority 150
 vrrp 20 preempt
!
! VLAN 30 — Distribution1 Master, Distribution2 Backup (Pr:100)
interface Vlan30
 vrrp 30 ip 192.168.30.254
 vrrp 30 priority 100
 vrrp 30 preempt
!
! VLAN 40 — Distribution2 Master (Pr:150)
interface Vlan40
 vrrp 40 ip 192.168.40.254
 vrrp 40 priority 150
 vrrp 40 preempt
```

### 6.6 OSPF

```cisco
router ospf 10
 router-id 2.2.2.2
 network 10.0.0.12 0.0.0.3 area 0
 network 10.0.0.16 0.0.0.3 area 0
 network 10.0.0.0 0.0.0.3 area 0
 network 192.168.10.0 0.0.0.255 area 0
 network 192.168.20.0 0.0.0.255 area 0
 network 192.168.30.0 0.0.0.255 area 0
 network 192.168.40.0 0.0.0.255 area 0
 passive-interface Vlan10
 passive-interface Vlan20
 passive-interface Vlan30
 passive-interface Vlan40
 default-information originate
```

### 6.7 Trunks

```cisco
! Trunk vers Access1
interface GigabitEthernet1/0
 switchport mode trunk
 switchport trunk encapsulation dot1q
 switchport trunk allowed vlan 10,20,30,40
 no shutdown
!
! Trunk vers Access2
interface GigabitEthernet1/1
 switchport mode trunk
 switchport trunk encapsulation dot1q
 switchport trunk allowed vlan 10,20,30,40
 no shutdown
```

### 6.8 Route par défaut

```cisco
ip route 0.0.0.0 0.0.0.0 10.0.0.18    ! via Pfsense1
ip route 0.0.0.0 0.0.0.0 10.0.0.14 10 ! via Pfsense2 (backup)
```

---

## 7. Configuration Access1

> Switch L2 — Tous les ports serveurs en VLAN 10 (servers), trunks vers Distribution.

### 7.1 VLANs

```cisco
hostname Access1
!
vlan 10
 name servers
vlan 20
 name production
vlan 30
 name sales
vlan 40
 name management
```

### 7.2 Trunks vers Distribution1 et Distribution2

```cisco
! Trunk vers Distribution1
interface GigabitEthernet0/0
 switchport mode trunk
 switchport trunk encapsulation dot1q
 switchport trunk allowed vlan 10,20,30,40
 spanning-tree portfast trunk
 no shutdown
!
! Trunk vers Distribution2 (redondance)
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk encapsulation dot1q
 switchport trunk allowed vlan 10,20,30,40
 spanning-tree portfast trunk
 no shutdown
```

### 7.3 Ports Accès Serveurs (tous en VLAN 10)

```cisco
! ServerWeb — 192.168.10.200
interface GigabitEthernet1/0
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 no shutdown
!
! ADDS+DNS — 192.168.10.10
interface GigabitEthernet1/1
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 no shutdown
!
! Tomcat+MySQL — 192.168.10.20
interface GigabitEthernet1/2
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 no shutdown
!
! TrueNAS — 192.168.10.100
interface GigabitEthernet1/3
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 no shutdown
```

### 7.4 STP (Spanning Tree Protocol)

```cisco
spanning-tree mode rapid-pvst
spanning-tree vlan 10,20,30,40 priority 32768
```

---

## 8. Configuration Access2

> Switch L2 — Ports clients sur VLAN 30 et VLAN 40.

### 8.1 VLANs

```cisco
hostname Access2
!
vlan 10
 name servers
vlan 20
 name production
vlan 30
 name sales
vlan 40
 name management
```

### 8.2 Trunks

```cisco
! Trunk vers Distribution1
interface GigabitEthernet0/0
 switchport mode trunk
 switchport trunk encapsulation dot1q
 switchport trunk allowed vlan 10,20,30,40
 spanning-tree portfast trunk
 no shutdown
!
! Trunk vers Distribution2
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk encapsulation dot1q
 switchport trunk allowed vlan 10,20,30,40
 spanning-tree portfast trunk
 no shutdown
```

### 8.3 Ports Accès Clients

```cisco
! PC1 — VLAN 30 (192.168.30.10)
interface GigabitEthernet1/0
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
 no shutdown
!
! PC2 — VLAN 40 (192.168.40.10)
interface GigabitEthernet1/1
 switchport mode access
 switchport access vlan 40
 spanning-tree portfast
 no shutdown
!
! PC3 — VLAN 30 (192.168.30.20)
interface GigabitEthernet1/2
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
 no shutdown
!
! PC4 — VLAN 30 (même port ou port dédié)
interface GigabitEthernet1/3
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
 no shutdown
```

### 8.4 STP

```cisco
spanning-tree mode rapid-pvst
spanning-tree vlan 10,20,30,40 priority 32768
```

---

## 9. Configuration OpenVPN Server (Pfsense)

### 9.1 CA et Certificats (System → Cert. Manager)

```
1. Créer une CA :
   Nom             : CA_VPN
   Méthode         : Create an internal Certificate Authority
   Key length      : 2048 (ou 4096)
   Digest Algorithm: SHA256
   Lifetime        : 3650 jours

2. Créer le certificat serveur :
   Nom             : CERT_VPN_SERVER
   Méthode         : Create an internal Certificate
   CA              : CA_VPN
   Type            : Server Certificate

3. Créer le certificat client :
   Nom             : CERT_VPN_CLIENT
   Méthode         : Create an internal Certificate
   CA              : CA_VPN
   Type            : Client Certificate
```

### 9.2 Serveur OpenVPN (VPN → OpenVPN → Servers)

```
Mode              : Remote Access (SSL/TLS)
Protocol          : UDP
Device Mode       : tun
Interface         : WAN1  (ou WAN CARP VIP)
Local Port        : 1194

TLS Configuration : ✓ Use a TLS Key (Generate)

Peer Certificate Authority  : CA_VPN
Server Certificate          : CERT_VPN_SERVER

Encryption Algorithm        : AES-256-GCM
Auth digest algorithm       : SHA256
Hardware Crypto              : No Hardware Crypto Acceleration

Tunnel Network              : 10.10.10.0/24
Redirect Gateway            : ✓ Force all client-generated IPv4 traffic through the tunnel

Local Network               : 192.168.10.0/24, 192.168.20.0/24, 192.168.30.0/24, 192.168.40.0/24

Concurrent Connections      : 10
Compression                 : Disabled
DNS Server 1                : 192.168.10.10   (ADDS+DNS)

Client Settings :
  Inter-client communication : ✓ Allow
```

### 9.3 Export du profil client

```
Installer le package : openvpn-client-export
VPN → OpenVPN → Client Export

Télécharger le fichier .ovpn pour le client Windows (OpenVPN Client)
```

### 9.4 Règle Firewall WAN pour OpenVPN

```
Firewall → Rules → WAN
Action    : Pass
Interface : WAN1
Protocol  : UDP
Dest Port : 1194
Desc      : Allow OpenVPN
```

---

## 10. Configuration des Serveurs

### 10.1 ServerWeb (192.168.10.200) — Apache/Nginx

```bash
# Ubuntu/Debian
sudo apt update && sudo apt install apache2 -y

# Configuration réseau /etc/netplan/01-netcfg.yaml
network:
  version: 2
  ethernets:
    eth0:
      addresses: [192.168.10.200/24]
      gateway4: 192.168.10.254
      nameservers:
        addresses: [192.168.10.10]
```

### 10.2 ADDS+DNS (192.168.10.10) — Windows Server AD DS + DNS

```powershell
# Fixer l'IP (PowerShell)
New-NetIPAddress -InterfaceAlias "Ethernet" `
  -IPAddress 192.168.10.10 `
  -PrefixLength 24 `
  -DefaultGateway 192.168.10.254

Set-DnsClientServerAddress -InterfaceAlias "Ethernet" `
  -ServerAddresses 192.168.10.10

# Promouvoir en contrôleur de domaine
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName "computime.local" `
  -DomainNetbiosName "COMPUTIME" `
  -SafeModeAdministratorPassword (ConvertTo-SecureString "P@ssword123!" -AsPlainText -Force) `
  -Force

# Configurer le DNS avec les zones directe/inverse
Add-DnsServerPrimaryZone -Name "computime.local" -ZoneFile "computime.local.dns"
Add-DnsServerPrimaryZone -Name "10.168.192.in-addr.arpa" -ZoneFile "10.168.192.in-addr.arpa.dns"

# Enregistrements DNS
Add-DnsServerResourceRecordA -Name "serverweb" -ZoneName "computime.local" -IPv4Address "192.168.10.200"
Add-DnsServerResourceRecordA -Name "tomcat"    -ZoneName "computime.local" -IPv4Address "192.168.10.20"
Add-DnsServerResourceRecordA -Name "nas"       -ZoneName "computime.local" -IPv4Address "192.168.10.100"
Add-DnsServerResourceRecordA -Name "pfsense1"  -ZoneName "computime.local" -IPv4Address "10.0.0.10"
```

### 10.3 Tomcat+MySQL (192.168.10.20) — Linux

```bash
# IP statique
network:
  version: 2
  ethernets:
    eth0:
      addresses: [192.168.10.20/24]
      gateway4: 192.168.10.254
      nameservers:
        addresses: [192.168.10.10]

# Installation
sudo apt update
sudo apt install default-jdk tomcat9 mysql-server -y

# Sécuriser MySQL
sudo mysql_secure_installation

# Créer DB applicative
mysql -u root -p
CREATE DATABASE appdb CHARACTER SET utf8mb4;
CREATE USER 'appuser'@'192.168.10.%' IDENTIFIED BY 'StrongPass!2024';
GRANT ALL ON appdb.* TO 'appuser'@'192.168.10.%';
FLUSH PRIVILEGES;
EXIT;
```

### 10.4 TrueNAS (192.168.10.100)

```
# Via l'interface web TrueNAS
Network → Interfaces
  IP Address : 192.168.10.100/24
  Gateway    : 192.168.10.254
  DNS Server : 192.168.10.10

# Partages réseau
Sharing → SMB :
  Path   : /mnt/pool1/partage
  Name   : PARTAGE_COMPUTIME
  Access : Domaine COMPUTIME\Domain Users

Sharing → NFS (pour les serveurs Linux) :
  Path    : /mnt/pool1/nfs
  Network : 192.168.10.0/24
```

---

## 11. Configuration des Clients VPCS

### PC1 — VLAN 30 (Sales)

```
ip 192.168.30.10 255.255.255.0 192.168.30.254
save
```

### PC2 — VLAN 40 (Management)

```
ip 192.168.40.10 255.255.255.0 192.168.40.254
save
```

### PC3 — VLAN 30 (Sales)

```
ip 192.168.30.20 255.255.255.0 192.168.30.254
save
```

### PC4 — VLAN 30 (Sales)

```
ip 192.168.30.30 255.255.255.0 192.168.30.254
save
```

---

## 12. Règles Firewall Pfsense

### 12.1 LAN → WAN (sortie internet pour tous les VLANs)

```
Firewall → Rules → LAN1

Règle 1 : VLAN10 vers Internet
  Action    : Pass
  Source    : 192.168.10.0/24
  Dest      : any
  Gateway   : FAILOVER_GW
  Desc      : VLAN10 sortie internet

Règle 2 : VLAN20 vers Internet
  Source    : 192.168.20.0/24
  Gateway   : FAILOVER_GW

Règle 3 : VLAN30 vers Internet
  Source    : 192.168.30.0/24
  Gateway   : FAILOVER_GW

Règle 4 : VLAN40 vers Internet (Management uniquement admin)
  Source    : 192.168.40.0/24
  Gateway   : FAILOVER_GW
```

### 12.2 Règles inter-VLANs

```
# VLAN30 (sales) → VLAN10 (servers) : accès HTTP/HTTPS uniquement
Règle :
  Source    : 192.168.30.0/24
  Dest      : 192.168.10.200 (ServerWeb)
  Protocol  : TCP
  Dest Port : 80, 443
  Action    : Pass

# VLAN20 (production) → VLAN10 (servers) : accès applicatif
Règle :
  Source    : 192.168.20.0/24
  Dest      : 192.168.10.0/24
  Protocol  : TCP
  Dest Port : 8080, 3306
  Action    : Pass

# VLAN40 (management) → tout : accès admin complet
Règle :
  Source    : 192.168.40.0/24
  Dest      : any
  Action    : Pass

# Bloquer tout le reste inter-VLAN
Règle (finale) :
  Source    : any
  Dest      : 192.168.0.0/16
  Action    : Block
```

### 12.3 Règles VPN → LAN

```
Firewall → Rules → OpenVPN

Règle :
  Source    : 10.10.10.0/24
  Dest      : 192.168.10.0/24, 192.168.20.0/24, 192.168.30.0/24, 192.168.40.0/24
  Protocol  : any
  Action    : Pass
  Desc      : VPN clients accès interne
```

---

## 13. Vérifications et Tests

### 13.1 Tests Distribution1/2 — OSPF et VRRP

```cisco
! Vérifier les voisins OSPF
show ip ospf neighbor

! Vérifier la table de routage OSPF
show ip route ospf

! Vérifier VRRP
show vrrp brief

! Résultat attendu VRRP sur Distribution1 :
! VLAN10 : State Backup  (Master = Distribution2)
! VLAN20 : State Backup  (Master = Distribution2)
! VLAN30 : State Master  (Priorité 150)
! VLAN40 : State Backup  (Master = Distribution2)
```

### 13.2 Tests CARP Pfsense

```
Status → CARP (failover)
→ Pfsense1 : MASTER
→ Pfsense2 : BACKUP

# Test bascule :
Arrêter Pfsense1 → Pfsense2 prend les VIPs CARP automatiquement
Redémarrer Pfsense1 → reprend le rôle Master (preempt actif)
```

### 13.3 Tests de connectivité (depuis VPCS)

```bash
# PC1 (VLAN30) → Gateway VRRP
ping 192.168.30.254

# PC1 → ServerWeb
ping 192.168.10.200

# PC1 → DNS
ping 192.168.10.10

# PC1 → Internet (via Pfsense NAT)
ping 8.8.8.8

# PC2 (VLAN40) → Management
ping 192.168.40.254
```

### 13.4 Test OpenVPN

```bash
# Depuis le client OpenVPN Windows (Cloud2)
# Après import du fichier .ovpn :
openvpn --config client.ovpn

# Vérifier l'IP tunnel obtenue (10.10.10.x)
ipconfig

# Test d'accès aux ressources internes
ping 192.168.10.200   # ServerWeb
ping 192.168.10.10    # ADDS+DNS
```

### 13.5 Test NAT Multi-WAN (Failover)

```bash
# Depuis un VPCS, vérifier la sortie internet
ping 8.8.8.8

# Couper ISP1 (WAN1) → vérifier basculement sur ISP2 (WAN2)
# Le ping doit continuer avec une légère interruption
# Pfsense → Status → Gateways → WAN1 doit passer en "Offline"
```

---

## Résumé des Adresses Clés

__

|Équipement|Interface|IP|
|---|---|---|
|ISP1|Cloud1|172.16.0.2 / 172.16.0.14|
|ISP2|Cloud1|172.16.0.18 / 172.16.0.6|
|Pfsense1|WAN1|[172.16.0.1/30](http://172.16.0.1/30 "http://172.16.0.1/30")|
|Pfsense1|WAN2|[172.16.0.17/30](http://172.16.0.17/30 "http://172.16.0.17/30")|
|Pfsense1|SYNC|[172.16.0.9/30](http://172.16.0.9/30 "http://172.16.0.9/30")|
|Pfsense1|LAN1|[10.0.0.10/30](http://10.0.0.10/30 "http://10.0.0.10/30")|
|Pfsense1|LAN2|[10.0.0.18/30](http://10.0.0.18/30 "http://10.0.0.18/30")|
|Pfsense2|WAN1|[172.16.0.13/30](http://172.16.0.13/30 "http://172.16.0.13/30")|
|Pfsense2|WAN2|[172.16.0.5/30](http://172.16.0.5/30 "http://172.16.0.5/30")|
|Pfsense2|SYNC|[172.16.0.10/30](http://172.16.0.10/30 "http://172.16.0.10/30")|
|Pfsense2|LAN1|[10.0.0.22/30](http://10.0.0.22/30 "http://10.0.0.22/30")|
|Pfsense2|LAN2|[10.0.0.14/30](http://10.0.0.14/30 "http://10.0.0.14/30")|
|Distribution1|P1→Pf1|[10.0.0.9/30](http://10.0.0.9/30 "http://10.0.0.9/30")|
|Distribution1|P2→Pf2|[10.0.0.21/30](http://10.0.0.21/30 "http://10.0.0.21/30")|
|Distribution1|OSPF|[10.0.0.1/30](http://10.0.0.1/30 "http://10.0.0.1/30")|
|Distribution2|P1→Pf1|[10.0.0.17/30](http://10.0.0.17/30 "http://10.0.0.17/30")|
|Distribution2|P2→Pf2|[10.0.0.13/30](http://10.0.0.13/30 "http://10.0.0.13/30")|
|Distribution2|OSPF|[10.0.0.2/30](http://10.0.0.2/30 "http://10.0.0.2/30")|
|VIP VRRP VLAN10||192.168.10.254|
|VIP VRRP VLAN20||192.168.20.254|
|VIP VRRP VLAN30||192.168.30.254|
|VIP VRRP VLAN40||192.168.40.254|
|ServerWeb|VLAN10|192.168.10.200|
|ADDS+DNS|VLAN10|192.168.10.10|
|Tomcat+MySQL|VLAN10|192.168.10.20|
|TrueNAS|VLAN10|192.168.10.100|
|Tunnel OpenVPN||[10.10.10.0/24](http://10.10.10.0/24 "http://10.10.10.0/24")|