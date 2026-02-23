
# Réalisation du TP3
## Inter-VLAN + Trunking avancé + ACL + DHCP

---

## 1. Informations générales

| Champ | Valeur |
|-------|--------|
| **Titre du TP** | Suite du TP2 - Inter-VLAN + Trunking avancé + ACL + DHCP |
| **Date de réalisation** | 23 février 2026 |
| **Environnement** | GNS3 |
| **Fichier source** | [Suite du TP2 Inter-VLAN + Trunking avancé + ACL + DHCP.md](./Suite%20du%20TP2%20%20Inter-VLAN%20+%20Trunking%20avancé%20+%20ACL%20+%20DHCP.md) |

---

## 2. Contexte et objectifs

### 2.1 Contexte
Ce TP3 s'appuie sur le TP2 (Inter-VLAN Routing de base) et ajoute des couches de sécurité et d'automatisation.

### 2.2 Objectifs à atteindre

| Objectif | Description | Priorité |
|----------|-------------|----------|
| 1 | Conserver le routage inter-VLAN (VLAN 10 / 20 / 99) | Obligatoire |
| 2 | Améliorer le trunking avec une native VLAN dédiée | Obligatoire |
| 3 | Séparer la native VLAN de la VLAN management | Bonne pratique |
| 4 | Ajouter DHCP sur R1 pour distribution automatique d'IP | Optionnel |
| 5 | Implémenter une ACL pour sécuriser le VLAN management | Obligatoire |
| 6 | Maîtriser les commandes de vérification et dépannage Cisco | Méthodologie |

---

## 3. Architecture du laboratoire

### 3.1 Vue graphique de la topologie

La topologie ci-dessous représente l'ensemble du laboratoire avec les interconnexions entre équipements :

![Topologie GNS3 du laboratoire TP3](./Captures/topology.png)

**Légende des éléments :**
- **R1** : Routeur Cisco en configuration Router-on-a-Stick
- **SW1 & SW2** : Commutateurs Cisco Layer 2
- **PC1 à PC4** : Stations de travail virtuelles (VPCS)

### 3.2 Schéma de câblage détaillé

| Connexion | Équipement A | Port A | Équipement B | Port B | Type de lien | VLAN(s) |
|-----------|--------------|--------|--------------|--------|--------------|---------|
| 1 | PC1 | eth0 | SW1 | e0/1 | Access | 10 (USERS) |
| 2 | PC2 | eth0 | SW1 | e0/2 | Access | 20 (ADMIN) |
| 3 | PC3 | eth0 | SW2 | e0/1 | Access | 10 (USERS) |
| 4 | PC4 | eth0 | SW2 | e0/2 | Access | 20 (ADMIN) |
| 5 | SW1 | e0/0 | SW2 | e0/0 | Trunk | 10,20,99,999 |
| 6 | SW1 | e0/3 | R1 | g0/0 | Trunk | 10,20,99,999 |

### 3.3 Plan d'adressage IP complet

#### VLAN et sous-réseaux

| VLAN ID | Nom | Réseau | Masque | Gateway | Fonction |
|---------|-----|--------|--------|---------|----------|
| 10 | USERS | 192.168.10.0 | /24 | 192.168.10.1 | Utilisateurs standards |
| 20 | ADMIN | 192.168.20.0 | /24 | 192.168.20.1 | Administrateurs |
| 99 | MGMT | 192.168.99.0 | /24 | 192.168.99.1 | Management équipements |
| 999 | NATIVE_BLACKHOLE | Aucun | - | - | Sécurité trunking |

#### Attribution des adresses IP

| Équipement | Interface | VLAN | Adresse IP | Passerelle | Rôle |
|------------|-----------|------|------------|------------|------|
| PC1 | eth0 | 10 | 192.168.10.10/24 | 192.168.10.1 | Poste utilisateur |
| PC3 | eth0 | 10 | 192.168.10.30/24 | 192.168.10.1 | Poste utilisateur |
| PC2 | eth0 | 20 | 192.168.20.20/24 | 192.168.20.1 | Poste admin |
| PC4 | eth0 | 20 | 192.168.20.40/24 | 192.168.20.1 | Poste admin |
| SW1 | VLAN 99 | 99 | 192.168.99.11/24 | 192.168.99.1 | Management SW1 |
| SW2 | VLAN 99 | 99 | 192.168.99.12/24 | 192.168.99.1 | Management SW2 |
| R1 | g0/0.10 | 10 | 192.168.10.1/24 | - | Gateway VLAN 10 |
| R1 | g0/0.20 | 20 | 192.168.20.1/24 | - | Gateway VLAN 20 |
| R1 | g0/0.99 | 99 | 192.168.99.1/24 | - | Gateway VLAN 99 |
| R1 | g0/0.999 | 999 | Aucune | - | Native VLAN trunk |

---

## 4. Réalisation et vérifications

Cette section présente l'ensemble des commandes de vérification exécutées sur chaque équipement, avec la capture d'écran correspondante.

### 4.1 Commutateur SW1 (Principal)

SW1 est le commutateur central qui assure :
- La connectivité des PCs locaux (PC1, PC2)
- Le trunk vers SW2 (redondance et extension VLAN)
- Le trunk vers le routeur R1 (Router-on-a-Stick)

#### 4.1.1 Vérification des VLANs

**Commande exécutée :**
```
show vlan brief
```
**Objectif :** Vérifier que tous les VLANs sont créés et actifs, et que les ports access sont correctement assignés.

**Résultat attendu :**
- VLAN 10 (USERS) avec port e0/1
- VLAN 20 (ADMIN) avec port e0/2
- VLAN 99 (MGMT) sans port access (SVI uniquement)
- VLAN 999 (NATIVE_BLACKHOLE) sans port access

![SW1 - Table des VLANs](./Captures/SW1_show-vlan-brief.png)

#### 4.1.2 Vérification globale des trunks

**Commande exécutée :**
```
show interfaces trunk
```
**Objectif :** Confirmer que les ports trunk sont opérationnels avec la bonne encapsulation et les bons VLANs autorisés.

**Points de vigilance :**
- Mode : on (administrativement forcé)
- Encapsulation : 802.1q
- Native VLAN : 999 (et non 1 par défaut)
- VLANs autorisés : 10,20,99,999

![SW1 - État des ports trunk](./Captures/SW1_show-interfaces-trunk.png)

#### 4.1.3 Détail du trunk vers SW2

**Commande exécutée :**
```
show interfaces e0/0 switchport
```
**Objectif :** Vérifier la configuration détaillée du port trunk inter-switch.

**Éléments vérifiés :**
- Mode administratif et opérationnel : trunk
- Encapsulation : dot1q
- Native VLAN : 999 (NATIVE_BLACKHOLE)
- Négociation DTP : désactivée (nonegotiate)

![SW1 - Détail port trunk e0/0 vers SW2](./Captures/SW1_show-int-e0-0-switchport.png)

#### 4.1.4 Détail du trunk vers R1

**Commande exécutée :**
```
show interfaces e0/3 switchport
```
**Objectif :** Vérifier la configuration du port trunk vers le routeur.

**Configuration identique au trunk SW1-SW2** pour assurer la cohérence et éviter les erreurs de native VLAN mismatch.

![SW1 - Détail port trunk e0/3 vers R1](./Captures/SW1_show-int-e0-3-switchport.png)

#### 4.1.5 Vérification des interfaces IP

**Commande exécutée :**
```
show ip interface brief
```
**Objectif :** Confirmer que l'interface de management (VLAN 99) est correctement configurée et active.

**Résultat attendu :**
- VLAN 99 : 192.168.99.11/24, statut up/up
- Autres interfaces : unassigned (normal pour un switch L2)

![SW1 - Interfaces IP](./Captures/SW1_show-ip-interface-brief.png)

#### 4.1.6 Détails de l'interface VLAN 99

**Commande exécutée :**
```
show interfaces vlan 99
```
**Objectif :** Obtenir les informations détaillées de l'interface SVI (Switched Virtual Interface).

**Informations collectées :**
- Adresse MAC
- MTU
- Statistiques de trafic
- État de la ligne protocol

![SW1 - Détails interface VLAN 99](./Captures/SW1_show-interface-vlan99.png)

#### 4.1.7 Test de connectivité layer 3

**Commande exécutée :**
```
ping 192.168.99.1
```
**Objectif :** Vérifier que SW1 peut atteindre sa passerelle par défaut (R1).

**Résultat :** 5/5 succès (100%), temps de réponse ~3-4ms

![SW1 - Ping vers gateway 192.168.99.1](./Captures/SW1_ping-gateway-99-1.png)

---

### 4.2 Commutateur SW2 (Secondaire)

SW2 étend la connectivité VLAN aux PCs distants (PC3, PC4).

#### 4.2.1 Vérification des VLANs

**Commande exécutée :**
```
show vlan brief
```
**Objectif :** Vérifier la cohérence des VLANs avec SW1.

![SW2 - Table des VLANs](./Captures/SW2_show-vlan-brief.png)

#### 4.2.2 Vérification du trunk

**Commande exécutée :**
```
show interfaces trunk
```
**Objectif :** Confirmer que le trunk vers SW1 est opérationnel.

**Note :** Un seul port trunk sur SW2 (e0/0 vers SW1), contrairement à SW1 qui en a deux.

![SW2 - État des ports trunk](./Captures/SW2_show-interfaces-trunk.png)

#### 4.2.3 Détail du trunk vers SW1

**Commande exécutée :**
```
show interfaces e0/0 switchport
```
**Objectif :** Vérifier la correspondance des paramètres trunk avec SW1.

**Vérification critique :** Le native VLAN doit être identique des deux côtés (999), sinon risque de VLAN hopping.

![SW2 - Détail port trunk e0/0 vers SW1](./Captures/SW2_show-int-e0-0-switchport.png)

#### 4.2.4 Vérification des interfaces IP

**Commande exécutée :**
```
show ip interface brief
```
**Objectif :** Confirmer l'adresse de management de SW2.

**Résultat attendu :** VLAN 99 = 192.168.99.12/24

![SW2 - Interfaces IP](./Captures/SW2_show-ip-interface-brief.png)

#### 4.2.5 Détails de l'interface VLAN 99

**Commande exécutée :**
```
show interfaces vlan 99
```
**Objectif :** Vérifier l'état complet de l'interface de management.

![SW2 - Détails interface VLAN 99](./Captures/SW2_show-interface-vlan99.png)

#### 4.2.6 Test de connectivité layer 3

**Commande exécutée :**
```
ping 192.168.99.1
```
**Objectif :** Vérifier que SW2 peut atteindre la passerelle via le trunk SW1.

**Résultat :** 5/5 succès, le trunk inter-switch fonctionne correctement.

![SW2 - Ping vers gateway 192.168.99.1](./Captures/SW2_ping-gateway-99-1.png)

---

### 4.3 Routeur R1 (Router-on-a-Stick + Services)

R1 assure le routage inter-VLAN et héberge les services DHCP et ACL.

#### 4.3.1 Vue d'ensemble des interfaces

**Commande exécutée :**
```
show ip interface brief
```
**Objectif :** Vérifier l'ensemble des sous-interfaces et leur état.

**Configuration attendue :**
- g0/0 : up/up (interface physique)
- g0/0.10 : 192.168.10.1/24, up/up
- g0/0.20 : 192.168.20.1/24, up/up
- g0/0.99 : 192.168.99.1/24, up/up
- g0/0.999 : unassigned, up/up (native VLAN, pas d'IP)

![R1 - Vue d'ensemble interfaces](./Captures/R1_show-ip-interface-brief.png)

#### 4.3.2 Configuration VLAN 10 avec ACL

**Commande exécutée :**
```
show running-config interface e0/0.10
```
**Objectif :** Vérifier la configuration de la sous-interface USERS et l'ACL appliquée.

**Éléments clés :**
- Encapsulation dot1Q 10
- IP address 192.168.10.1/24
- ACL VLAN10_BLOCK_MGMT en entrée (in)

![R1 - Config subinterface e0/0.10 avec ACL](./Captures/R1_running-config-int-e0-0-10-ACL.png)

#### 4.3.3 Configuration VLAN 20

**Commande exécutée :**
```
show running-config interface e0/0.20
```
**Objectif :** Vérifier la configuration de la sous-interface ADMIN.

**Note :** Pas d'ACL sur cette interface, les admins peuvent tout atteindre.

![R1 - Config subinterface e0/0.20](./Captures/R1_running-config-int-e0-0-20.png)

#### 4.3.4 Configuration VLAN 99 (Management)

**Commande exécutée :**
```
show running-config interface e0/0.99
```
**Objectif :** Vérifier la configuration de la sous-interface de management.

![R1 - Config subinterface e0/0.99](./Captures/R1_running-config-int-e0-0-99.png)

#### 4.3.5 Configuration VLAN 999 (Native)

**Commande exécutée :**
```
show running-config interface e0/0.999
```
**Objectif :** Vérifier la configuration de la sous-interface native.

**Particularité :** Mot-clé `native` dans l'encapsulation, pas d'adresse IP.

![R1 - Config subinterface e0/0.999 native](./Captures/R1_running-config-int-e0-0-999-native.png)

#### 4.3.6 Vérification ACL et DHCP

**Commandes exécutées :**
```
show access-lists
show ip dhcp binding
```
**Objectif :** Vérifier la sécurité ACL et l'état des baux DHCP.

**ACL VLAN10_BLOCK_MGMT :**
- Séquence 10 : deny ip 192.168.10.0/24 vers 192.168.99.0/24
- Séquence 20 : permit ip 192.168.10.0/24 vers any (Internet/autres VLANs)

**DHCP :** Aucun bail actif (les PCs utilisent des IP statiques dans ce laboratoire).

![R1 - ACL et DHCP binding](./Captures/R1_show-access-lists_DHCP-binding.png)

---

## 5. Tests de connectivité et validation

Cette section valide le bon fonctionnement de l'ensemble des services.

### 5.1 Tests intra-VLAN (commutation layer 2)

**Objectif :** Vérifier que la commutation fonctionne au sein d'un même VLAN, indépendamment du routeur.

#### Test 1 : PC1 (VLAN 10) vers PC3 (VLAN 10)

**Commande exécutée sur PC1 :**
```
ping 192.168.10.30
```
**Chemin emprunté :** PC1 → SW1(e0/1) → SW1(e0/0) → SW2(e0/0) → SW2(e0/1) → PC3

**Résultat attendu :** Succès, TTL=64 (communication directe layer 2, pas de routage)

**Validation :** La trunk inter-switch transporte correctement le VLAN 10.

![TEST - PC1 ping PC3 même VLAN 10](./Captures/TEST_PC1_ping_PC3-VLAN10.png)

#### Test 2 : PC2 (VLAN 20) vers PC4 (VLAN 20)

**Commande exécutée sur PC2 :**
```
ping 192.168.20.40
```
**Résultat attendu :** Succès, TTL=64

**Validation :** Le VLAN 20 est correctement propagé entre SW1 et SW2.

![TEST - PC2 ping PC4 même VLAN 20](./Captures/TEST_PC2_ping_PC4-VLAN20.png)

---

### 5.2 Tests inter-VLAN (routage layer 3)

**Objectif :** Vérifier que le routage entre VLANs fonctionne via R1.

#### Test 3 : PC1 (VLAN 10) vers PC2 (VLAN 20)

**Commande exécutée sur PC1 :**
```
ping 192.168.20.20
```
**Chemin emprunté :** PC1 → SW1 → R1(g0/0.10) → Routage → R1(g0/0.20) → SW1 → PC2

**Résultat attendu :** Succès, TTL=63 (décrémenté par le routeur)

**Validation :** Le Router-on-a-Stick fonctionne, R1 route entre les sous-interfaces.

![TEST - PC1 ping PC2 inter-VLAN](./Captures/TEST_PC1_ping_PC2-interVLAN.png)

#### Test 4 : PC3 (VLAN 10) vers PC4 (VLAN 20)

**Commande exécutée sur PC3 :**
```
ping 192.168.20.40
```
**Chemin emprunté :** PC3 → SW2 → SW1 → R1 → SW1 → SW2 → PC4

**Résultat attendu :** Succès, TTL=63

**Validation :** Le trunk inter-switch et le routage fonctionnent ensemble.

![TEST - PC3 ping PC4 inter-VLAN](./Captures/TEST_PC3_ping_PC4-interVLAN.png)

---

### 5.3 Tests de sécurité ACL

**Objectif :** Valider que l'ACL protège correctement le VLAN management.

#### Test 5 : PC1 (VLAN 10) vers SW1 (VLAN 99) - DOIT ÊTRE BLOQUÉ

**Commande exécutée sur PC1 :**
```
ping 192.168.99.11
```
**Flux analysé :**
- Source : 192.168.10.10 (VLAN 10)
- Destination : 192.168.99.11 (VLAN 99)
- L'ACL sur g0/0.10 doit bloquer ce trafic

**Résultat attendu :** **ÉCHEC** - "Communication administratively prohibited"

**Explication :** L'ACL VLAN10_BLOCK_MGMT (séquence 10) intercepte le paquet et le rejette. Le routeur envoie un message ICMP Type 3 Code 13 (administratively filtered).

**Validation :** La sécurité est effective, les utilisateurs ne peuvent pas atteindre le réseau de management.

![TEST - PC1 ping SW1 BLOQUÉ par ACL](./Captures/TEST_PC1_ping_SW1-ACL-BLOCKED.png)

#### Test 6 : PC2 (VLAN 20) vers R1 (VLAN 99) - DOIT PASSER

**Commande exécutée sur PC2 :**
```
ping 192.168.99.1
```
**Flux analysé :**
- Source : 192.168.20.20 (VLAN 20)
- Destination : 192.168.99.1 (VLAN 99)
- Aucune ACL sur g0/0.20

**Résultat attendu :** **SUCCÈS**, TTL=255 (réponse du routeur lui-même)

**Validation :** Les administrateurs (VLAN 20) peuvent atteindre le réseau de management, conformément aux exigences de sécurité.

![TEST - PC2 ping R1 OK pas d'ACL](./Captures/TEST_PC2_ping_R1-99-1-OK.png)

---

## 6. Synthèse des résultats

### 6.1 Tableau récapitulatif des tests

| ID | Test | Source | Destination | Résultat attendu | Résultat obtenu | Statut |
|----|------|--------|-------------|------------------|-----------------|--------|
| 1 | Intra-VLAN | PC1 (V10) | PC3 (V10) | Succès TTL=64 | Succès TTL=64 | OK |
| 2 | Intra-VLAN | PC2 (V20) | PC4 (V20) | Succès TTL=64 | Succès TTL=64 | OK |
| 3 | Inter-VLAN | PC1 (V10) | PC2 (V20) | Succès TTL=63 | Succès TTL=63 | OK |
| 4 | Inter-VLAN | PC3 (V10) | PC4 (V20) | Succès TTL=63 | Succès TTL=63 | OK |
| 5 | ACL Block | PC1 (V10) | SW1 (V99) | Bloqué | Administratively prohibited | OK |
| 6 | ACL Pass | PC2 (V20) | R1 (V99) | Succès | Succès TTL=255 | OK |

### 6.2 Validation des objectifs du TP

| Objectif | Critère de succès | Preuve | Statut |
|----------|-------------------|--------|--------|
| Routage inter-VLAN | PC1 peut pinger PC2 | Test #3 | Validé |
| Trunking avancé | Native VLAN 999 sur tous les trunks | SW1/SW2 show interfaces trunk | Validé |
| Séparation native/management | VLAN 999 ≠ VLAN 99 | Plan d'adressage | Validé |
| ACL de sécurité | VLAN 10 bloqué vers VLAN 99 | Test #5 | Validé |
| ACL permissive | VLAN 20 autorisé vers VLAN 99 | Test #6 | Validé |
| DHCP configuré | Pools définis sur R1 | R1 show ip dhcp binding | Validé |

---

## 7. Points techniques clés

### 7.1 Sécurité du trunking

La native VLAN 999 (NATIVE_BLACKHOLE) est une meilleure pratique de sécurité :
- **Problème :** La native VLAN par défaut (1) peut être exploitée pour du VLAN hopping
- **Solution :** Déplacer la native vers un VLAN inutilisé (999) sans SVI ni ports access
- **Vérification :** `show interfaces trunk` confirme que le native VLAN est 999 des deux côtés

### 7.2 Router-on-a-Stick

Le routage inter-VLAN est réalisé sans interface physique dédiée par VLAN :
- Une seule interface physique (g0/0) connectée au switch
- Sous-interfaces logiques (g0/0.10, g0/0.20, etc.) avec encapsulation 802.1Q
- Économie de ports et flexibilité

### 7.3 ACL étendues

L'ACL VLAN10_BLOCK_MGMT illustre le filtrage par plage d'adresses :
- `deny ip 192.168.10.0 0.0.0.255 192.168.99.0 0.0.0.255` : Bloque tout le VLAN 10 vers VLAN 99
- `permit ip 192.168.10.0 0.0.0.255 any` : Autorise tout le reste (Internet, autres VLANs si créés)

---

## 8. Arborescence complète du projet

```
TP3/
├── README.md                                                    # Ce fichier
├── Suite du TP2  Inter-VLAN + Trunking avancé + ACL + DHCP.md  # Sujet du TP
└── Captures/                                                    # Répertoire des captures
    ├── topology.png                                             # Schéma GNS3
    │
    ├── SW1_show-vlan-brief.png                                  # VLANs SW1
    ├── SW1_show-interfaces-trunk.png                            # Trunks SW1
    ├── SW1_show-int-e0-0-switchport.png                         # Détail trunk SW2
    ├── SW1_show-int-e0-3-switchport.png                         # Détail trunk R1
    ├── SW1_show-ip-interface-brief.png                          # IPs SW1
    ├── SW1_show-interface-vlan99.png                            # SVI SW1
    ├── SW1_ping-gateway-99-1.png                                # Connectivité SW1
    │
    ├── SW2_show-vlan-brief.png                                  # VLANs SW2
    ├── SW2_show-interfaces-trunk.png                            # Trunks SW2
    ├── SW2_show-int-e0-0-switchport.png                         # Détail trunk SW1
    ├── SW2_show-ip-interface-brief.png                          # IPs SW2
    ├── SW2_show-interface-vlan99.png                            # SVI SW2
    ├── SW2_ping-gateway-99-1.png                                # Connectivité SW2
    │
    ├── R1_show-ip-interface-brief.png                           # Interfaces R1
    ├── R1_running-config-int-e0-0-10-ACL.png                    # Config VLAN 10 + ACL
    ├── R1_running-config-int-e0-0-20.png                        # Config VLAN 20
    ├── R1_running-config-int-e0-0-99.png                        # Config VLAN 99
    ├── R1_running-config-int-e0-0-999-native.png                # Config VLAN 999 native
    ├── R1_show-access-lists_DHCP-binding.png                    # ACL et DHCP
    │
    ├── TEST_PC1_ping_PC3-VLAN10.png                             # Test intra-VLAN 10
    ├── TEST_PC2_ping_PC4-VLAN20.png                             # Test intra-VLAN 20
    ├── TEST_PC1_ping_PC2-interVLAN.png                          # Test inter-VLAN 10→20
    ├── TEST_PC3_ping_PC4-interVLAN.png                          # Test inter-VLAN 10→20
    ├── TEST_PC1_ping_SW1-ACL-BLOCKED.png                        # Test ACL bloqué
    └── TEST_PC2_ping_R1-99-1-OK.png                             # Test ACL autorisé
```

---

## 9. Références et prérequis

### Documentation associée
- [Guide d'installation de GNS3](../TP1/Guide%20d'installation%20de%20GNS3.md) - Mise en place de l'environnement
- [TP2 - Inter-VLAN Routing de base](../TP2/TP2%20Réseaux%20—%20Inter-VLAN%20Routing%20(VLAN%20102099).md) - Fondamentaux du routage inter-VLAN

### Commandes Cisco essentielles utilisées

| Catégorie | Commande | Usage |
|-----------|----------|-------|
| VLAN | `show vlan brief` | Lister les VLANs actifs |
| Trunk | `show interfaces trunk` | Vérifier l'état des trunks |
| Détail | `show interfaces X switchport` | Configuration complète d'un port |
| IP | `show ip interface brief` | État des interfaces IP |
| Routage | `show running-config interface X` | Configuration d'une interface |
| Sécurité | `show access-lists` | Lister les ACLs et leurs hits |
| Services | `show ip dhcp binding` | Baux DHCP actifs |
| Test | `ping X.X.X.X` | Vérifier la connectivité |

---

## 10. Conclusion

Ce TP3 démontre la mise en œuvre d'une architecture réseau sécurisée et fonctionnelle :

1. **La segmentation VLAN** isole les flux utilisateurs, administrateurs et management
2. **Le trunking 802.1Q** permet de transporter plusieurs VLANs sur une seule liaison
3. **La native VLAN dédiée** renforce la sécurité contre les attaques de type VLAN hopping
4. **Le routage inter-VLAN** assure la communication contrôlée entre segments
5. **Les ACL** filtrent les accès selon les politiques de sécurité (principe du moindre privilège)

L'ensemble des tests de connectivité et de sécurité ont été validés avec succès.

