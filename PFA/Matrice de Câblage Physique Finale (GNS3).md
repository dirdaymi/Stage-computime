## ☁️ 1. Zone Périmétrique (Cloud & FAI)

### 1.1. Équipement : ISP1
| Port Local | Connecté à l'Équipement | Port Distant | Type de Lien / Rôle |
| :--- | :--- | :--- | :--- |
| **Ethernet0/0** | Cloud1 | `eth0` | Accès Internet WAN1 |
| **Ethernet0/1** | pfSense-Master | `Ethernet0` | Liaison Inter-Routeur |
| **Ethernet0/2** | pfSense-Slave | `Ethernet2` | Liaison Inter-Routeur |
| **Ethernet0/3** | *Vide* | N/A | N/A |

### 1.2. Équipement : ISP2
| Port Local | Connecté à l'Équipement | Port Distant | Type de Lien / Rôle |
| :--- | :--- | :--- | :--- |
| **Ethernet0/0** | Cloud1 | `eth1` | Accès Internet WAN2 |
| **Ethernet0/1** | pfSense-Slave | `Ethernet0` | Liaison Inter-Routeur |
| **Ethernet0/2** | pfSense-Master | `Ethernet2` | Liaison Inter-Routeur |
| **Ethernet0/3** | *Vide* | N/A | N/A |

---

## 🛡️ 2. Zone Pare-feux (Haute Disponibilité Périmétrique)

### 2.1. Équipement : pfSense-Master
| Port Local | Connecté à l'Équipement | Port Distant | Rôle Logique |
| :--- | :--- | :--- | :--- |
| **Ethernet0** | ISP1 | `Ethernet0/1` | Interface WAN1 Principal |
| **Ethernet1** | pfSense-Slave | `Ethernet1` | Lien dédié Synchronisation CARP (Sync) |
| **Ethernet2** | ISP2 | `Ethernet0/2` | Interface WAN2 Secours |
| **Ethernet3** | Distribution-1 | `Ethernet0/0` | Uplink LAN principal vers Cœur |
| **Ethernet4** | Distribution-2 | `Ethernet0/1` | Uplink LAN croisé vers Cœur |

### 2.2. Équipement : pfSense-Slave
| Port Local | Connecté à l'Équipement | Port Distant | Rôle Logique |
| :--- | :--- | :--- | :--- |
| **Ethernet0** | ISP2 | `Ethernet0/1` | Interface WAN2 Secours |
| **Ethernet1** | pfSense-Master | `Ethernet1` | Lien dédié Synchronisation CARP (Sync) |
| **Ethernet2** | ISP1 | `Ethernet0/2` | Interface WAN1 Principal |
| **Ethernet3** | Distribution-2 | `Ethernet0/0` | Uplink LAN principal vers Cœur |
| **Ethernet4** | Distribution-1 | `Ethernet0/1` | Uplink LAN croisé vers Cœur |

---

## 🎛️ 3. Zone Cœur & Distribution (Routage L3)

### 3.1. Équipement : Distribution-1
| Port Local | Connecté à l'Équipement | Port Distant | Mode de Port / Rôle |
| :--- | :--- | :--- | :--- |
| **Ethernet0/0** | pfSense-Master | `Ethernet3` | Routé L3 (Interconnexion LAN1) |
| **Ethernet0/1** | pfSense-Slave | `Ethernet4` | Routé L3 (Interconnexion LAN1) |
| **Ethernet0/2** | Distribution-2 | `Ethernet0/2` | Routé L3 (Lien Cœur OSPF Area 0) |
| **Ethernet0/3** | Access-1 | `Ethernet0/0` | Trunk 802.1Q (Lien Principal Distribution) |
| **Ethernet1/0** | Access-2 | `Ethernet0/2` | Trunk 802.1Q (Lien Croisé Redondant) |
| **Ethernet1/1** | *Vide* | N/A | N/A |

### 3.2. Équipement : Distribution-2
| Port Local | Connecté à l'Équipement | Port Distant | Mode de Port / Rôle |
| :--- | :--- | :--- | :--- |
| **Ethernet0/0** | pfSense-Slave | `Ethernet3` | Routé L3 (Interconnexion LAN2) |
| **Ethernet0/1** | pfSense-Master | `Ethernet4` | Routé L3 (Interconnexion LAN2) |
| **Ethernet0/2** | Distribution-1 | `Ethernet0/2` | Routé L3 (Lien Cœur OSPF Area 0) |
| **Ethernet0/3** | Access-2 | `Ethernet0/0` | Trunk 802.1Q (Lien Principal Distribution) |
| **Ethernet1/0** | Access-1 | `Ethernet0/2` | Trunk 802.1Q (Lien Croisé Redondant) |
| **Ethernet1/1** | *Vide* | N/A | N/A |

---

## 🔌 4. Zone Accès (Commutation L2 & Terminaux)

### 4.1. Équipement : Access-1 (Commutation Serveurs)
*Spécification Trunking : allowed vlan 10,20,30,40,50 | native vlan 40*

| Port Local | Connecté à l'Équipement | Port Distant | Mode / VLAN | Terminal Associé |
| :--- | :--- | :--- | :--- | :--- |
| **Ethernet0/0** | Distribution-1 | `Ethernet0/3` | Trunk 802.1Q | Inter-Switch |
| **Ethernet0/1** | Access-2 | `Ethernet0/1` | Trunk 802.1Q | Maillage inter-accès L2 |
| **Ethernet0/2** | Distribution-2 | `Ethernet1/0` | Trunk 802.1Q | Inter-Switch |
| **Ethernet0/3** | Server-Web | `Ethernet0` | Access / VLAN 10 | Serveur Web Externe |
| **Ethernet1/0** | ADDS+DNS | `Ethernet0` | Access / VLAN 10 | Contrôleur de Domaine |
| **Ethernet1/1** | Tomcat+Mysql | `Ethernet0` | Access / VLAN 10 | Serveur Applicatif & BDD |
| **Ethernet1/2** | TrueNas | `Ethernet0` | Access / VLAN 10 | Serveur de Stockage NAS |
| **Ethernet1/3** | *Vide* | N/A | N/A | N/A |
| **Ethernet2/0** | *Vide* | N/A | N/A | N/A |

### 4.2. Équipement : Access-2 (Commutation Clients)
*Spécification Trunking : allowed vlan 10,20,30,40,50 | native vlan 40*

| Port Local | Connecté à l'Équipement | Port Distant | Mode / VLAN | Terminal Associé |
| :--- | :--- | :--- | :--- | :--- |
| **Ethernet0/0** | Distribution-2 | `Ethernet0/3` | Trunk 802.1Q | Inter-Switch |
| **Ethernet0/1** | Access-1 | `Ethernet0/1` | Trunk 802.1Q | Maillage inter-accès L2 |
| **Ethernet0/2** | Distribution-1 | `Ethernet1/0` | Trunk 802.1Q | Inter-Switch |
| **Ethernet0/3** | PC-Admin | `Ethernet0` | Access / VLAN 50 | Station Administrateur 1 |
| **Ethernet1/0** | PC-Admin2 | `Ethernet0` | Access / VLAN 50 | Station Administrateur 2 |
| **Ethernet1/1** | PC1 | `Ethernet0` | Access / VLAN 20 | Poste Production 1 |
| **Ethernet1/2** | PC2 | `Ethernet0` | Access / VLAN 20 | Poste Production 2 |
| **Ethernet1/3** | PC3 | `Ethernet0` | Access / VLAN 30 | Poste Force de Vente |
| **Ethernet2/0** | PC4 | `Ethernet0` | Access / VLAN 40 | Poste Management |