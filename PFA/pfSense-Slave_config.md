# pfSense-Slave — Configuration complète

## Important — Ce qui vient de la synchronisation XMLRPC

Les éléments suivants sont automatiquement répliqués depuis pfSense-Master
via XMLRPC — NE PAS les reconfigurer manuellement sur pfSense-Slave :
- Règles Firewall
- NAT Outbound
- VIP CARP
- Configuration OpenVPN
- Configuration Snort (à configurer manuellement malgré tout — non couvert par XMLRPC)

## Ce qui est PROPRE à pfSense-Slave (à configurer manuellement)

---

## Plan d'adressage pfSense-Slave

| Interface | Port GNS3 | IP | Rôle |
|---|---|---|---|
| WAN1 | Ethernet0 | 172.16.0.6/30 | ISP2 (gateway 172.16.0.5) |
| WAN2 | Ethernet2 | 172.16.0.14/30 | ISP1 (gateway 172.16.0.13) |
| SYNC | Ethernet1 | 172.16.0.10/30 | CARP Sync vers pfSense-Master |
| LAN1 | Ethernet3 | 10.0.0.14/30 | Vers Distribution-2 |
| LAN2 | Ethernet4 | 10.0.0.18/30 | Vers Distribution-1 |

---

## 1. Assignation des interfaces (Interfaces > Assignments)

```
vtnet0 → WAN1
vtnet1 → SYNC  (renommer OPT1 → SYNC)
vtnet2 → WAN2  (renommer OPT2 → WAN2)
vtnet3 → LAN1  (renommer LAN → LAN1)
vtnet4 → LAN2  (renommer OPT3 → LAN2)
```

## 2. Configuration des interfaces (propres au Slave)

### WAN1 (vtnet0) — Attention : ISP2, pas ISP1
```
Type : Static IPv4
IP   : 172.16.0.6 / 30
GW   : 172.16.0.5  → nommer WAN1_GW
```

### WAN2 (vtnet2) — ISP1 en secours
```
Type : Static IPv4
IP   : 172.16.0.14 / 30
GW   : 172.16.0.13 → nommer WAN2_GW
```

### SYNC (vtnet1)
```
Type : Static IPv4
IP   : 172.16.0.10 / 30
GW   : aucune
```

### LAN1 (vtnet3) — vers Distribution-2 (pas Distribution-1)
```
Type : Static IPv4
IP   : 10.0.0.14 / 30
GW   : aucune
```

### LAN2 (vtnet4) — vers Distribution-1
```
Type : Static IPv4
IP   : 10.0.0.18 / 30
GW   : aucune
```

---

## 3. VIP CARP — Advertising Skew (Backup)

Après synchronisation XMLRPC depuis Master, les VIP CARP apparaissent.
Modifier leur Skew pour s'assurer que Slave reste Backup :

```
Firewall > Virtual IPs > Edit chaque VIP CARP

VIP LAN1 (10.0.0.9/30) :
  Advertising Skew : 100  ← Slave reste Backup

VIP LAN2 (10.0.0.21/30) :
  Advertising Skew : 100
```

---

## 4. Gateway Group (créé automatiquement par sync — vérifier les tiers)

```
System > Routing > Gateway Groups > FAILOVER_GW

WAN1_GW : Tier 1  (physiquement ISP2 sur le Slave)
WAN2_GW : Tier 2  (physiquement ISP1 en secours)
```

---

## 5. OSPF via FRR (à configurer manuellement — non synchronisé)

### Installation
```
System > Package Manager > frr > Install
```

### Configuration OSPF (Services > FRR > OSPF)
```
Enable OSPF : ✓
Router ID   : 10.0.0.14

Interfaces :
  LAN1 (10.0.0.14/30) → Area 0.0.0.0
  LAN2 (10.0.0.18/30) → Area 0.0.0.0

Redistribute :
  ✓ Connected
  ✓ Default route
```

### Fichier frr.conf équivalent
```
frr version 8.x
frr defaults traditional
hostname pfSense-Slave
!
router ospf
 ospf router-id 10.0.0.14
 network 10.0.0.12/30 area 0.0.0.0
 network 10.0.0.16/30 area 0.0.0.0
 redistribute connected
 default-information originate always
!
line vty
!
```

---

## 6. Snort IDS/IPS (à configurer manuellement — non synchronisé)

```
System > Package Manager > snort > Install
Services > Snort > Global Settings > Enable ET Open ✓
Services > Snort > Updates > Update Rules

Interfaces :
  WAN1 : Block Offenders ✓, Block Both ✓, Kill States ✓
  WAN2 : Block Offenders ✓, Block Both ✓, Kill States ✓
```

---

## 7. Vérification finale après configuration

```
Status > CARP (failover)
  LAN1 → doit afficher BACKUP
  LAN2 → doit afficher BACKUP

Status > Gateways > Gateway Groups
  FAILOVER_GW → WAN1_GW Online (Tier 1), WAN2_GW Online (Tier 2)
```

### Test de bascule CARP
```
Sur pfSense-Master :
  Status > CARP > Enter Persistent CARP Maintenance Mode

Sur pfSense-Slave :
  Status > CARP → doit afficher MASTER sur LAN1 et LAN2
```
