# Réalisation du TP3 : Inter-VLAN + Trunking avancé + ACL + DHCP

## Informations générales

- **Titre du TP** : Suite du TP2 - Inter-VLAN + Trunking avancé + ACL + DHCP
- **Date de réalisation** : 23 février 2026
- **Environnement** : GNS3
- **Fichier source** : [Suite du TP2  Inter-VLAN + Trunking avancé + ACL + DHCP.md](./Suite%20du%20TP2%20%20Inter-VLAN%20+%20Trunking%20avancé%20+%20ACL%20+%20DHCP.md)

---

## Architecture du laboratoire

### Topologie

[Architecture du réseau](./Captures/topology.png)
```

    VLAN 10 (Users) : 192.168.10.10 (PC1), 192.168.10.30(PC3)
    VLAN 20 (Admins) :  192.168.20.20 (PC2),  192.168.20.40 (PC4)
    VLAN 99 (Management): 192.168.99.11 (SW1), 192.168.99.12 (SW2), 192.168.99.1 (R1)
    VLAN 999 (Native/Blackhole): Sécurité du trunking
```

### Plan d'adressage

| VLAN | Nom | Réseau | Gateway | Fonction |
|------|-----|--------|---------|----------|
| 10 | USERS | 192.168.10.0/24 | 192.168.10.1 | Utilisateurs |
| 20 | ADMIN | 192.168.20.0/24 | 192.168.20.1 | Administrateurs |
| 99 | MGMT | 192.168.99.0/24 | 192.168.99.1 | Management |
| 999 | NATIVE_BLACKHOLE | Aucun | - | Native VLAN sécurisée |

---

## Captures d'écran de la réalisation

### 1. Configuration des commutateurs

#### SW1 - Commutateur principal

| Commande | Description | Fichier |
|----------|-------------|---------|
| `show vlan brief` | Table des VLANs actifs | [SW1_show-vlan-brief.png](./Captures/SW1_show-vlan-brief.png) |
| `show interfaces trunk` | État des ports trunk | [SW1_show-interfaces-trunk.png](./Captures/SW1_show-interfaces-trunk.png) |
| `show interfaces e0/0 switchport` | Détail port trunk vers SW2 | [SW1_show-int-e0-0-switchport.png](./Captures/SW1_show-int-e0-0-switchport.png) |
| `show interfaces e0/3 switchport` | Détail port trunk vers R1 | [SW1_show-int-e0-3-switchport.png](./Captures/SW1_show-int-e0-3-switchport.png) |
| `show ip interface brief` | Interfaces IP (SVI VLAN 99) | [SW1_show-ip-interface-brief.png](./Captures/SW1_show-ip-interface-brief.png) |
| `show interfaces vlan 99` | Détails interface management | [SW1_show-interface-vlan99.png](./Captures/SW1_show-interface-vlan99.png) |
| `ping 192.168.99.1` | Test connectivité gateway | [SW1_ping-gateway-99-1.png](./Captures/SW1_ping-gateway-99-1.png) |

#### SW2 - Commutateur secondaire

| Commande | Description | Fichier |
|----------|-------------|---------|
| `show vlan brief` | Table des VLANs actifs | [SW2_show-vlan-brief.png](./Captures/SW2_show-vlan-brief.png) |
| `show interfaces trunk` | État des ports trunk | [SW2_show-interfaces-trunk.png](./Captures/SW2_show-interfaces-trunk.png) |
| `show interfaces e0/0 switchport` | Détail port trunk vers SW1 | [SW2_show-int-e0-0-switchport.png](./Captures/SW2_show-int-e0-0-switchport.png) |
| `show ip interface brief` | Interfaces IP (SVI VLAN 99) | [SW2_show-ip-interface-brief.png](./Captures/SW2_show-ip-interface-brief.png) |
| `show interfaces vlan 99` | Détails interface management | [SW2_show-interface-vlan99.png](./Captures/SW2_show-interface-vlan99.png) |
| `ping 192.168.99.1` | Test connectivité gateway | [SW2_ping-gateway-99-1.png](./Captures/SW2_ping-gateway-99-1.png) |

---

### 2. Configuration du routeur R1

| Commande | Description | Fichier |
|----------|-------------|---------|
| `show ip interface brief` | Vue d'ensemble interfaces et sous-interfaces | [R1_show-ip-interface-brief.png](./Captures/R1_show-ip-interface-brief.png) |
| `show running-config interface e0/0.10` | Subinterface VLAN 10 avec ACL | [R1_running-config-int-e0-0-10-ACL.png](./Captures/R1_running-config-int-e0-0-10-ACL.png) |
| `show running-config interface e0/0.20` | Subinterface VLAN 20 | [R1_running-config-int-e0-0-20.png](./Captures/R1_running-config-int-e0-0-20.png) |
| `show running-config interface e0/0.99` | Subinterface VLAN 99 management | [R1_running-config-int-e0-0-99.png](./Captures/R1_running-config-int-e0-0-99.png) |
| `show running-config interface e0/0.999` | Subinterface VLAN 999 native | [R1_running-config-int-e0-0-999-native.png](./Captures/R1_running-config-int-e0-0-999-native.png) |
| `show access-lists` et `show ip dhcp binding` | ACL et baux DHCP | [R1_show-access-lists_DHCP-binding.png](./Captures/R1_show-access-lists_DHCP-binding.png) |

---

### 3. Tests de connectivité

#### Tests intra-VLAN (même VLAN)

| Test | Résultat attendu | Fichier |
|------|------------------|---------|
| PC1 (192.168.10.10) → PC3 (192.168.10.30) | Succès (TTL=64) | [TEST_PC1_ping_PC3-VLAN10.png](./Captures/TEST_PC1_ping_PC3-VLAN10.png) |
| PC2 (192.168.20.20) → PC4 (192.168.20.40) | Succès (TTL=64) | [TEST_PC2_ping_PC4-VLAN20.png](./Captures/TEST_PC2_ping_PC4-VLAN20.png) |

#### Tests inter-VLAN (routage)

| Test | Résultat attendu | Fichier |
|------|------------------|---------|
| PC1 (VLAN 10) → PC2 (VLAN 20) | Succès (TTL=63) | [TEST_PC1_ping_PC2-interVLAN.png](./Captures/TEST_PC1_ping_PC2-interVLAN.png) |
| PC3 (VLAN 10) → PC4 (VLAN 20) | Succès (TTL=63) | [TEST_PC3_ping_PC4-interVLAN.png](./Captures/TEST_PC3_ping_PC4-interVLAN.png) |

#### Tests de sécurité ACL

| Test | Résultat attendu | Fichier |
|------|------------------|---------|
| PC1 (VLAN 10) → SW1 (192.168.99.11) | **Bloqué** - Communication administratively prohibited | [TEST_PC1_ping_SW1-ACL-BLOCKED.png](./Captures/TEST_PC1_ping_SW1-ACL-BLOCKED.png) |
| PC2 (VLAN 20) → R1 (192.168.99.1) | **Succès** - VLAN 20 non restreint | [TEST_PC2_ping_R1-99-1-OK.png](./Captures/TEST_PC2_ping_R1-99-1-OK.png) |

---

## Points clés de la configuration

### 1. Trunking avancé avec Native VLAN dédiée

Tous les ports trunk utilisent :
- Encapsulation 802.1Q
- Native VLAN 999 (NATIVE_BLACKHOLE) - sécurité contre VLAN hopping
- Allowed VLANs : 10, 20, 99, 999
- Mode `nonegotiate` pour désactiver DTP

### 2. Router-on-a-Stick

Configuration sur R1 avec sous-interfaces :
- g0/0.10 : VLAN 10 USERS (192.168.10.1/24)
- g0/0.20 : VLAN 20 ADMIN (192.168.20.1/24)
- g0/0.99 : VLAN 99 MGMT (192.168.99.1/24)
- g0/0.999 : VLAN 999 NATIVE (pas d'adresse IP)

### 3. Sécurité ACL

ACL étendue `VLAN10_BLOCK_MGMT` appliquée sur g0/0.10 :
```
10 deny ip 192.168.10.0 0.0.0.255 192.168.99.0 0.0.0.255
20 permit ip 192.168.10.0 0.0.0.255 any
```

### 4. DHCP (configuration présente)

Pools configurés pour distribution automatique :
- VLAN10_USERS : 192.168.10.21-254
- VLAN20_ADMIN : 192.168.20.21-254

---

## Validation des objectifs

| Objectif | Statut | Preuve |
|----------|--------|--------|
| Routage inter-VLAN fonctionnel | OK | Tests PC1→PC2, PC3→PC4 |
| Trunking avec native VLAN dédiée | OK | SW1/SW2 show interfaces trunk |
| Séparation native VLAN / management VLAN | OK | VLAN 999 vs VLAN 99 |
| ACL bloquant VLAN 10 vers management | OK | TEST_PC1_ping_SW1-ACL-BLOCKED.png |
| VLAN 20 accède au management | OK | TEST_PC2_ping_R1-99-1-OK.png |
| DHCP configuré | OK | R1_show-access-lists_DHCP-binding.png |

---

## Arborescence du projet

```
TP3/
├── Suite du TP2  Inter-VLAN + Trunking avancé + ACL + DHCP.md  (sujet)
├── README.md                                                    (ce fichier)
└── Captures/
    ├── SW1_show-vlan-brief.png
    ├── SW1_show-interfaces-trunk.png
    ├── SW1_show-int-e0-0-switchport.png
    ├── SW1_show-int-e0-3-switchport.png
    ├── SW1_show-ip-interface-brief.png
    ├── SW1_show-interface-vlan99.png
    ├── SW1_ping-gateway-99-1.png
    ├── SW2_show-vlan-brief.png
    ├── SW2_show-interfaces-trunk.png
    ├── SW2_show-int-e0-0-switchport.png
    ├── SW2_show-ip-interface-brief.png
    ├── SW2_show-interface-vlan99.png
    ├── SW2_ping-gateway-99-1.png
    ├── R1_show-ip-interface-brief.png
    ├── R1_running-config-int-e0-0-10-ACL.png
    ├── R1_running-config-int-e0-0-20.png
    ├── R1_running-config-int-e0-0-99.png
    ├── R1_running-config-int-e0-0-999-native.png
    ├── R1_show-access-lists_DHCP-binding.png
    ├── TEST_PC1_ping_PC3-VLAN10.png
    ├── TEST_PC2_ping_PC4-VLAN20.png
    ├── TEST_PC1_ping_PC2-interVLAN.png
    ├── TEST_PC3_ping_PC4-interVLAN.png
    ├── TEST_PC1_ping_SW1-ACL-BLOCKED.png
    └── TEST_PC2_ping_R1-99-1-OK.png
```

---

## Références

- [Guide d'installation de GNS3](../TP1/Guide%20d'installation%20de%20GNS3.md)
- [TP2 - Inter-VLAN Routing de base](../TP2/TP2%20Réseaux%20—%20Inter-VLAN%20Routing%20(VLAN%20102099).md)

