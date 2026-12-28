# 📋 Guide de Déploiement Complet — Infrastructure Computime

## Ordre de déploiement obligatoire

```
Étape 1 → Access-1 + Access-2     (L2 pur, pas de dépendances)
Étape 2 → Distribution-1 + Distribution-2  (dépend des VLANs Access)
Étape 3 → ISP1 + ISP2             (indépendants, mais besoin de Cloud/NAT GNS3)
Étape 4 → pfSense-Master          (dépend ISP1/ISP2 et Distribution)
Étape 5 → pfSense-Slave           (dépend pfSense-Master pour sync XMLRPC)
```

---

## Étape 1 — Chargement des Access switches

### Méthode (GNS3 console)
```
Clic droit sur Access-1 → Edit config → coller le contenu de Access-1_startup-config.cfg
Clic droit sur Access-2 → Edit config → coller le contenu de Access-2_startup-config.cfg
Redémarrer les deux nœuds
```

### Vérifications post-démarrage
```cisco
Access-1#show vlan brief
! Attendu : VLAN 10/20/30/40/50 actifs, VLAN 999 suspended

Access-1#show interfaces trunk
! Attendu : Et0/0, Et0/1, Et0/2 en mode trunking, native vlan 999

Access-2#show spanning-tree vlan 40
! Attendu : Root = Distribution-2 (priorité 4096)
```

---

## Étape 2 — Chargement des Distribution switches

### Méthode
```
Clic droit sur Distribution-1 → Edit config → coller Distribution-1_startup-config.cfg
Clic droit sur Distribution-2 → Edit config → coller Distribution-2_startup-config.cfg
Redémarrer les deux nœuds
```

### Vérifications post-démarrage
```cisco
Distribution-1#show ip route
! Attendu : routes C (connected) pour tous les VLANs et liens pfSense
!           routes O (OSPF) pour les réseaux de Distribution-2

Distribution-1#show vrrp brief
! Attendu :
!   Vlan10 : Master (priorité 150)
!   Vlan20 : Master (priorité 150)
!   Vlan30 : Backup (priorité 100)
!   Vlan40 : Backup (priorité 100)
!   Vlan50 : Master (priorité 150)

Distribution-2#show ip ospf neighbor
! Attendu : voisin 1.1.1.1 en état FULL/- sur Ethernet0/2

Distribution-1#show ip ospf neighbor
! Attendu : voisin 2.2.2.2 en état FULL/- sur Ethernet0/2
```

### Test de connectivité L3 inter-Distribution
```cisco
Distribution-1#ping 192.168.40.252 source vlan 40
! Attendu : 5/5 succès

Distribution-2#ping 192.168.40.253 source vlan 40
! Attendu : 5/5 succès
```

### Test depuis les PC (après Access configurés)
```
PC4> ping 192.168.40.252    ! SVI Distribution-2 — doit répondre
PC4> ping 192.168.40.253    ! SVI Distribution-1 — doit répondre
PC4> ping 192.168.40.254    ! VIP VRRP — doit répondre
```

> ATTENTION — Si ping vers .254 timeout mais .252 fonctionne :
> Vérifier que ACL_DIRECTION n'est pas appliquée deux fois
> et que les deux Distribution ont bien ip routing actif :
>   Distribution-1#show ip cef
>   Distribution-2#show ip cef

---

## Étape 3 — Configuration ISP1 et ISP2

### Méthode
```
Clic droit sur ISP1 → Edit config → coller ISP1_startup-config.cfg
Clic droit sur ISP2 → Edit config → coller ISP2_startup-config.cfg
```

### Configuration du nœud Cloud GNS3 (CRITIQUE)

Avec GNS3 VM sous VMware/VirtualBox, le nœud Cloud doit pointer
vers l'interface NAT de la VM GNS3, pas l'interface Host-Only.

```
Dans VMware : utiliser VMnet8 (NAT) — donne accès à Internet
Dans VirtualBox : utiliser l'interface en mode NAT ou Bridged

Dans GNS3 > Edition du nœud Cloud :
  Sélectionner : eth1 (ou l'interface NAT de la GNS3 VM)
  PAS eth0 (Host-Only, pas d'accès Internet)
```

### Alternative recommandée — Nœud NAT GNS3
```
Remplacer le nœud Cloud par : End Devices > NAT
Ce nœud gère automatiquement le DHCP et le NAT vers Internet.

Sur ISP1/ISP2 :
  interface e0/0
   ip address dhcp
   no shutdown
  ip route 0.0.0.0 0.0.0.0 dhcp
```

### Vérifications ISP
```cisco
ISP1#show ip interface brief
! Attendu : Et0/0 avec IP dhcp obtenue, Et0/1 = 172.16.0.2, Et0/2 = 172.16.0.14

ISP1#ping 8.8.8.8
! Attendu : 5/5 succès (confirme accès Internet)

ISP1#ping 172.16.0.1
! Attendu : timeout (pfSense pas encore configuré)
```

---

## Étape 4 — Configuration pfSense-Master

Suivre le document pfSense-Master_config.md dans cet ordre :

```
1. Assignation interfaces
2. Configuration IP de chaque interface
3. Gateway Group FAILOVER_GW
4. NAT Outbound (10 règles)
5. Règles Firewall (WAN1, LAN1, LAN2, OpenVPN)
6. VIP CARP (LAN1 et LAN2)
7. Synchronisation XMLRPC vers pfSense-Slave
8. Installation + configuration FRR/OSPF  ← CRITIQUE
9. OpenVPN serveur
10. Snort WAN1 + WAN2
```

### Vérification OSPF FRR (la plus importante)
```
Diagnostics > Command Prompt :
  pfctl -sr | grep ospf
  ps aux | grep zebra

Sur Distribution-1 :
  show ip ospf neighbor
  ! Attendu : 3 voisins (2.2.2.2 + ID pfSense-Master + ID pfSense-Slave)

  show ip route | include O
  ! Attendu : O* 0.0.0.0/0 via 10.0.0.9 ou 10.0.0.10 (route par défaut)
  ! C'est cette ligne qui donne accès à Internet aux VLANs internes
```

### Test de connectivité complète
```
PC4> ping 8.8.8.8
! Attendu : 5/5 succès (trafic : PC4 → Access-2 → Distribution-2 → pfSense → ISP → Internet)
```

---

## Étape 5 — Configuration pfSense-Slave

Suivre pfSense-Slave_config.md :

```
1. Assignation interfaces (propres au Slave)
2. Configuration IP (attention aux adresses différentes de Master)
3. Attendre synchronisation XMLRPC depuis Master (automatique)
4. Vérifier et ajuster Skew CARP → 100 (Backup)
5. Installer + configurer FRR/OSPF (non synchronisé)
6. Installer + configurer Snort (non synchronisé)
```

### Vérification CARP finale
```
pfSense-Master : Status > CARP → LAN1/LAN2 : MASTER
pfSense-Slave  : Status > CARP → LAN1/LAN2 : BACKUP
```

---

## Points critiques récapitulatifs

### 1. ACL_DIRECTION — deny SSH sans "log" sur image IOU
```
Ces deux lignes ne doivent PAS avoir le mot-clé "log" :
  deny tcp 192.168.40.0 0.0.0.255 host 192.168.10.253 eq 22
  deny tcp 192.168.40.0 0.0.0.255 host 192.168.10.252 eq 22
Raison : limitation de l'image IOU Adventerprise — "eq 22 log"
génère une erreur "Ambiguous command" même en saisie manuelle.
```

### 2. OSPF FRR sur pfSense — indispensable pour l'accès Internet
```
Sans FRR/OSPF actif sur les deux pfSense, les Distribution n'ont
pas de route 0.0.0.0/0 et les PC internes ne peuvent pas sortir
sur Internet même si pfSense lui-même est connecté.
```

### 3. Native VLAN 999 — cohérence obligatoire sur les 10 interfaces trunk
```
Tout mismatch native VLAN génère %CDP-4-NATIVE_VLAN_MISMATCH
et des pertes de trames intermittentes difficiles à diagnostiquer.
Vérifier : show interfaces trunk | include Native
```

### 4. ip ospf network point-to-point sur le lien Cœur
```
Distribution-1 Ethernet0/2 et Distribution-2 Ethernet0/2 doivent
avoir cette commande pour éviter l'élection DR/BDR inutile sur
un lien /30 point-à-point.
Vérifier : show ip ospf neighbor → état doit être FULL/-
```

### 5. spanning-tree link-type point-to-point sur tous les trunks
```
Sans cette commande, les ports restent en mode "Shared" (Shr)
ce qui empêche Rapid-PVST+ de converger rapidement et cause
des pertes de paquets intermittentes.
```

---

## Plan d'adressage complet

| Équipement | Interface | IP/Masque | Rôle |
|---|---|---|---|
| ISP1 | e0/0 | DHCP | Vers Cloud/NAT Internet |
| ISP1 | e0/1 | 172.16.0.2/30 | Vers pfSense-Master WAN1 |
| ISP1 | e0/2 | 172.16.0.14/30 | Vers pfSense-Slave WAN2 |
| ISP2 | e0/0 | DHCP | Vers Cloud/NAT Internet |
| ISP2 | e0/1 | 172.16.0.6/30 | Vers pfSense-Slave WAN1 |
| ISP2 | e0/2 | 172.16.0.18/30 | Vers pfSense-Master WAN2 |
| pfSense-Master | WAN1 | 172.16.0.1/30 | Vers ISP1 |
| pfSense-Master | WAN2 | 172.16.0.17/30 | Vers ISP2 |
| pfSense-Master | SYNC | 172.16.0.9/30 | CARP Sync |
| pfSense-Master | LAN1 | 10.0.0.10/30 | Vers Distribution-1 |
| pfSense-Master | LAN2 | 10.0.0.22/30 | Vers Distribution-2 |
| pfSense-Master | VIP LAN1 | 10.0.0.9/30 | CARP VIP |
| pfSense-Master | VIP LAN2 | 10.0.0.21/30 | CARP VIP |
| pfSense-Slave | WAN1 | 172.16.0.6/30 | Vers ISP2 |
| pfSense-Slave | WAN2 | 172.16.0.14/30 | Vers ISP1 |
| pfSense-Slave | SYNC | 172.16.0.10/30 | CARP Sync |
| pfSense-Slave | LAN1 | 10.0.0.14/30 | Vers Distribution-2 |
| pfSense-Slave | LAN2 | 10.0.0.18/30 | Vers Distribution-1 |
| Distribution-1 | e0/0 | 10.0.0.9/30 | Vers pfSense-Master LAN1 |
| Distribution-1 | e0/1 | 10.0.0.17/30 | Vers pfSense-Slave LAN2 |
| Distribution-1 | e0/2 | 10.0.0.1/30 | Lien Cœur OSPF |
| Distribution-1 | Vlan10 | 192.168.10.253/24 | SVI Servers |
| Distribution-1 | Vlan20 | 192.168.20.253/24 | SVI Production |
| Distribution-1 | Vlan30 | 192.168.30.253/24 | SVI Sales |
| Distribution-1 | Vlan40 | 192.168.40.253/24 | SVI Direction |
| Distribution-1 | Vlan50 | 192.168.50.253/24 | SVI Admins |
| Distribution-2 | e0/0 | 10.0.0.13/30 | Vers pfSense-Slave LAN1 |
| Distribution-2 | e0/1 | 10.0.0.21/30 | Vers pfSense-Master LAN2 |
| Distribution-2 | e0/2 | 10.0.0.2/30 | Lien Cœur OSPF |
| Distribution-2 | Vlan10 | 192.168.10.252/24 | SVI Servers |
| Distribution-2 | Vlan20 | 192.168.20.252/24 | SVI Production |
| Distribution-2 | Vlan30 | 192.168.30.252/24 | SVI Sales |
| Distribution-2 | Vlan40 | 192.168.40.252/24 | SVI Direction |
| Distribution-2 | Vlan50 | 192.168.50.252/24 | SVI Admins |
| VIP VRRP | — | 192.168.10.254/24 | Passerelle Servers |
| VIP VRRP | — | 192.168.20.254/24 | Passerelle Production |
| VIP VRRP | — | 192.168.30.254/24 | Passerelle Sales |
| VIP VRRP | — | 192.168.40.254/24 | Passerelle Direction |
| VIP VRRP | — | 192.168.50.254/24 | Passerelle Admins |
| ADDS+DNS | e0 | 192.168.10.10/24 | GW: 192.168.10.254 |
| Server-Web | e0 | 192.168.10.200/24 | GW: 192.168.10.254 |
| Tomcat+MySQL | e0 | 192.168.10.20/24 | GW: 192.168.10.254 |
| TrueNAS | e0 | 192.168.10.100/24 | GW: 192.168.10.254 |
| PC-Admin | e0 | 192.168.50.20/24 | GW: 192.168.50.254 |
| PC-Admin2 | e0 | 192.168.50.30/24 | GW: 192.168.50.254 |
| PC1 | e0 | 192.168.20.20/24 | GW: 192.168.20.254 |
| PC2 | e0 | 192.168.20.30/24 | GW: 192.168.20.254 |
| PC3 | e0 | 192.168.30.20/24 | GW: 192.168.30.254 |
| PC4 | e0 | 192.168.40.30/24 | GW: 192.168.40.254 |
| Client_OpenVPN | e0 | DHCP via OpenVPN | Tunnel 10.10.10.0/24 |
