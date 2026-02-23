\# Réalisation du TP3 : Inter-VLAN + Trunking avancé + ACL + DHCP



\## Informations générales



\- \*\*Titre du TP\*\* : Suite du TP2 - Inter-VLAN + Trunking avancé + ACL + DHCP

\- \*\*Date de réalisation\*\* : 23 février 2026

\- \*\*Environnement\*\* : GNS3

\- \*\*Fichier source\*\* : \[Suite du TP2  Inter-VLAN + Trunking avancé + ACL + DHCP.md](./Suite%20du%20TP2%20%20Inter-VLAN%20+%20Trunking%20avancé%20+%20ACL%20+%20DHCP.md)



---



\## Architecture du laboratoire



\### Topologie



\[Architecture du réseau](./Captures/topology.png)

```



&nbsp;   VLAN 10 (Users) : 192.168.10.10 (PC1), 192.168.10.30(PC3)

&nbsp;   VLAN 20 (Admins) :  192.168.20.20 (PC2),  192.168.20.40 (PC4)

&nbsp;   VLAN 99 (Management): 192.168.99.11 (SW1), 192.168.99.12 (SW2), 192.168.99.1 (R1)

&nbsp;   VLAN 999 (Native/Blackhole): Sécurité du trunking

```



\### Plan d'adressage



| VLAN | Nom | Réseau | Gateway | Fonction |

|------|-----|--------|---------|----------|

| 10 | USERS | 192.168.10.0/24 | 192.168.10.1 | Utilisateurs |

| 20 | ADMIN | 192.168.20.0/24 | 192.168.20.1 | Administrateurs |

| 99 | MGMT | 192.168.99.0/24 | 192.168.99.1 | Management |

| 999 | NATIVE\_BLACKHOLE | Aucun | - | Native VLAN sécurisée |



---



\## Captures d'écran de la réalisation



\### 1. Configuration des commutateurs



\#### SW1 - Commutateur principal



| Commande | Description | Fichier |

|----------|-------------|---------|

| `show vlan brief` | Table des VLANs actifs | \[SW1\_show-vlan-brief.png](./Captures/SW1\_show-vlan-brief.png) |

| `show interfaces trunk` | État des ports trunk | \[SW1\_show-interfaces-trunk.png](./Captures/SW1\_show-interfaces-trunk.png) |

| `show interfaces e0/0 switchport` | Détail port trunk vers SW2 | \[SW1\_show-int-e0-0-switchport.png](./Captures/SW1\_show-int-e0-0-switchport.png) |

| `show interfaces e0/3 switchport` | Détail port trunk vers R1 | \[SW1\_show-int-e0-3-switchport.png](./Captures/SW1\_show-int-e0-3-switchport.png) |

| `show ip interface brief` | Interfaces IP (SVI VLAN 99) | \[SW1\_show-ip-interface-brief.png](./Captures/SW1\_show-ip-interface-brief.png) |

| `show interfaces vlan 99` | Détails interface management | \[SW1\_show-interface-vlan99.png](./Captures/SW1\_show-interface-vlan99.png) |

| `ping 192.168.99.1` | Test connectivité gateway | \[SW1\_ping-gateway-99-1.png](./Captures/SW1\_ping-gateway-99-1.png) |



\#### SW2 - Commutateur secondaire



| Commande | Description | Fichier |

|----------|-------------|---------|

| `show vlan brief` | Table des VLANs actifs | \[SW2\_show-vlan-brief.png](./Captures/SW2\_show-vlan-brief.png) |

| `show interfaces trunk` | État des ports trunk | \[SW2\_show-interfaces-trunk.png](./Captures/SW2\_show-interfaces-trunk.png) |

| `show interfaces e0/0 switchport` | Détail port trunk vers SW1 | \[SW2\_show-int-e0-0-switchport.png](./Captures/SW2\_show-int-e0-0-switchport.png) |

| `show ip interface brief` | Interfaces IP (SVI VLAN 99) | \[SW2\_show-ip-interface-brief.png](./Captures/SW2\_show-ip-interface-brief.png) |

| `show interfaces vlan 99` | Détails interface management | \[SW2\_show-interface-vlan99.png](./Captures/SW2\_show-interface-vlan99.png) |

| `ping 192.168.99.1` | Test connectivité gateway | \[SW2\_ping-gateway-99-1.png](./Captures/SW2\_ping-gateway-99-1.png) |



---



\### 2. Configuration du routeur R1



| Commande | Description | Fichier |

|----------|-------------|---------|

| `show ip interface brief` | Vue d'ensemble interfaces et sous-interfaces | \[R1\_show-ip-interface-brief.png](./Captures/R1\_show-ip-interface-brief.png) |

| `show running-config interface e0/0.10` | Subinterface VLAN 10 avec ACL | \[R1\_running-config-int-e0-0-10-ACL.png](./Captures/R1\_running-config-int-e0-0-10-ACL.png) |

| `show running-config interface e0/0.20` | Subinterface VLAN 20 | \[R1\_running-config-int-e0-0-20.png](./Captures/R1\_running-config-int-e0-0-20.png) |

| `show running-config interface e0/0.99` | Subinterface VLAN 99 management | \[R1\_running-config-int-e0-0-99.png](./Captures/R1\_running-config-int-e0-0-99.png) |

| `show running-config interface e0/0.999` | Subinterface VLAN 999 native | \[R1\_running-config-int-e0-0-999-native.png](./Captures/R1\_running-config-int-e0-0-999-native.png) |

| `show access-lists` et `show ip dhcp binding` | ACL et baux DHCP | \[R1\_show-access-lists\_DHCP-binding.png](./Captures/R1\_show-access-lists\_DHCP-binding.png) |



---



\### 3. Tests de connectivité



\#### Tests intra-VLAN (même VLAN)



| Test | Résultat attendu | Fichier |

|------|------------------|---------|

| PC1 (192.168.10.10) → PC3 (192.168.10.30) | Succès (TTL=64) | \[TEST\_PC1\_ping\_PC3-VLAN10.png](./Captures/TEST\_PC1\_ping\_PC3-VLAN10.png) |

| PC2 (192.168.20.20) → PC4 (192.168.20.40) | Succès (TTL=64) | \[TEST\_PC2\_ping\_PC4-VLAN20.png](./Captures/TEST\_PC2\_ping\_PC4-VLAN20.png) |



\#### Tests inter-VLAN (routage)



| Test | Résultat attendu | Fichier |

|------|------------------|---------|

| PC1 (VLAN 10) → PC2 (VLAN 20) | Succès (TTL=63) | \[TEST\_PC1\_ping\_PC2-interVLAN.png](./Captures/TEST\_PC1\_ping\_PC2-interVLAN.png) |

| PC3 (VLAN 10) → PC4 (VLAN 20) | Succès (TTL=63) | \[TEST\_PC3\_ping\_PC4-interVLAN.png](./Captures/TEST\_PC3\_ping\_PC4-interVLAN.png) |



\#### Tests de sécurité ACL



| Test | Résultat attendu | Fichier |

|------|------------------|---------|

| PC1 (VLAN 10) → SW1 (192.168.99.11) | \*\*Bloqué\*\* - Communication administratively prohibited | \[TEST\_PC1\_ping\_SW1-ACL-BLOCKED.png](./Captures/TEST\_PC1\_ping\_SW1-ACL-BLOCKED.png) |

| PC2 (VLAN 20) → R1 (192.168.99.1) | \*\*Succès\*\* - VLAN 20 non restreint | \[TEST\_PC2\_ping\_R1-99-1-OK.png](./Captures/TEST\_PC2\_ping\_R1-99-1-OK.png) |



---



\## Points clés de la configuration



\### 1. Trunking avancé avec Native VLAN dédiée



Tous les ports trunk utilisent :

\- Encapsulation 802.1Q

\- Native VLAN 999 (NATIVE\_BLACKHOLE) - sécurité contre VLAN hopping

\- Allowed VLANs : 10, 20, 99, 999

\- Mode `nonegotiate` pour désactiver DTP



\### 2. Router-on-a-Stick



Configuration sur R1 avec sous-interfaces :

\- g0/0.10 : VLAN 10 USERS (192.168.10.1/24)

\- g0/0.20 : VLAN 20 ADMIN (192.168.20.1/24)

\- g0/0.99 : VLAN 99 MGMT (192.168.99.1/24)

\- g0/0.999 : VLAN 999 NATIVE (pas d'adresse IP)



\### 3. Sécurité ACL



ACL étendue `VLAN10\_BLOCK\_MGMT` appliquée sur g0/0.10 :

```

10 deny ip 192.168.10.0 0.0.0.255 192.168.99.0 0.0.0.255

20 permit ip 192.168.10.0 0.0.0.255 any

```



\### 4. DHCP (configuration présente)



Pools configurés pour distribution automatique :

\- VLAN10\_USERS : 192.168.10.21-254

\- VLAN20\_ADMIN : 192.168.20.21-254



---



\## Validation des objectifs



| Objectif | Statut | Preuve |

|----------|--------|--------|

| Routage inter-VLAN fonctionnel | OK | Tests PC1→PC2, PC3→PC4 |

| Trunking avec native VLAN dédiée | OK | SW1/SW2 show interfaces trunk |

| Séparation native VLAN / management VLAN | OK | VLAN 999 vs VLAN 99 |

| ACL bloquant VLAN 10 vers management | OK | TEST\_PC1\_ping\_SW1-ACL-BLOCKED.png |

| VLAN 20 accède au management | OK | TEST\_PC2\_ping\_R1-99-1-OK.png |

| DHCP configuré | OK | R1\_show-access-lists\_DHCP-binding.png |



---



\## Arborescence du projet



```

TP3/

├── Suite du TP2  Inter-VLAN + Trunking avancé + ACL + DHCP.md  (sujet)

├── README.md                                                    (ce fichier)

└── Captures/

&nbsp;   ├── SW1\_show-vlan-brief.png

&nbsp;   ├── SW1\_show-interfaces-trunk.png

&nbsp;   ├── SW1\_show-int-e0-0-switchport.png

&nbsp;   ├── SW1\_show-int-e0-3-switchport.png

&nbsp;   ├── SW1\_show-ip-interface-brief.png

&nbsp;   ├── SW1\_show-interface-vlan99.png

&nbsp;   ├── SW1\_ping-gateway-99-1.png

&nbsp;   ├── SW2\_show-vlan-brief.png

&nbsp;   ├── SW2\_show-interfaces-trunk.png

&nbsp;   ├── SW2\_show-int-e0-0-switchport.png

&nbsp;   ├── SW2\_show-ip-interface-brief.png

&nbsp;   ├── SW2\_show-interface-vlan99.png

&nbsp;   ├── SW2\_ping-gateway-99-1.png

&nbsp;   ├── R1\_show-ip-interface-brief.png

&nbsp;   ├── R1\_running-config-int-e0-0-10-ACL.png

&nbsp;   ├── R1\_running-config-int-e0-0-20.png

&nbsp;   ├── R1\_running-config-int-e0-0-99.png

&nbsp;   ├── R1\_running-config-int-e0-0-999-native.png

&nbsp;   ├── R1\_show-access-lists\_DHCP-binding.png

&nbsp;   ├── TEST\_PC1\_ping\_PC3-VLAN10.png

&nbsp;   ├── TEST\_PC2\_ping\_PC4-VLAN20.png

&nbsp;   ├── TEST\_PC1\_ping\_PC2-interVLAN.png

&nbsp;   ├── TEST\_PC3\_ping\_PC4-interVLAN.png

&nbsp;   ├── TEST\_PC1\_ping\_SW1-ACL-BLOCKED.png

&nbsp;   └── TEST\_PC2\_ping\_R1-99-1-OK.png

```



---



\## Références



\- \[Guide d'installation de GNS3](../TP1/Guide%20d'installation%20de%20GNS3.md)

\- \[TP2 - Inter-VLAN Routing de base](../TP2/TP2%20Réseaux%20—%20Inter-VLAN%20Routing%20(VLAN%20102099).md)





