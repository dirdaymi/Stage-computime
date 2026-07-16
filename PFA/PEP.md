# 🛡️ PFA : Architecture Réseau d'Entreprise Sécurisée & Haute Disponibilité

## 🎯 Objectifs du Projet
Concevoir, simuler et valider une infrastructure réseau d'entreprise (Computime) hautement disponible et sécurisée "Defense in Depth" (Défense en profondeur).

L'architecture intègre la redondance matérielle, la segmentation logique stricte, le contrôle d'accès interne (ACL L3) et la détection/prévention d'intrusions périmétriques (IDS/IPS).

**Technologies clés :** GNS3, VMware, Cisco IOS (VLAN, STP, Native VLAN, OSPF, VRRP, ACL), pfSense (CARP, Multi-WAN, OpenVPN, Snort IDS), Windows Server 2025 (AD/DNS), Linux (Apache/Tomcat/MySQL), TrueNAS.

---

## 🏗️ 1. Topologie et Plan d'Adressage

### 1.1. Segmentation LAN (VLANs)
| VLAN | Nom | Réseau | Passerelle (VRRP VIP) | Équipements finaux |
| :--- | :--- | :--- | :--- | :--- |
| **VLAN 10** | Servers | `192.168.10.0/24` | `192.168.10.254` | SrvWeb (.200), ADDS+DNS (.10), Tomcat+Mysql (.20), TrueNAS (.100) |
| **VLAN 20** | Production | `192.168.20.0/24` | `192.168.20.254` | PC1 (.20), PC2 (.30) |
| **VLAN 30** | Sales | `192.168.30.0/24` | `192.168.30.254` | PC3 (.20) |
| **VLAN 40** | Management | `192.168.40.0/24` | `192.168.40.254` | PC4 (.30) - *VLAN Natif sur les Trunks* |
| **VLAN 50** | Admins | `192.168.50.0/24` | `192.168.50.254` | PC-Admin (.20), PC-Admin2 (.30) |

> **Stratégie VRRP & STP (Load Balancing)**
> - **Distribution-1** est Master VRRP et Root STP pour les **VLANs 10, 20 et 50** (Priorité 150).
> - **Distribution-2** est Master VRRP et Root STP pour les **VLANs 30 et 40** (Priorité 150).

### 1.2. Liaisons Interconnectées (Point-à-Point /30)
* **OSPF Area 0 (Cœur) :** `10.0.0.0/30` (Lien inter-Distribution IOU3 ↔ IOU4)
* **LAN vers pfSense :** `10.0.0.8/30`, `10.0.0.16/30`, `10.0.0.20/30`, `10.0.0.12/30`
* **Synchronisation CARP :** `172.16.0.8/30` (Lien direct Pfsense1 ↔ Pfsense2)

### 1.3. Réseaux WAN & VPN
* **Sortie Internet :** Multi-WAN via ISP1 (`172.16.0.0/30` et `172.16.0.12/30`) et ISP2 (`172.16.0.16/30` et `172.16.0.4/30`).
* **Tunnel OpenVPN :** `10.10.10.0/24` (Accès distant sécurisé).

---

## 🔐 2. Politique de Sécurité (Defense in Depth)

### 2.1. Contrôle d'Accès Interne (ACLs Cisco L3)
Déployées sur Distribution-1 et Distribution-2 pour filtrer le trafic au plus près de la source :
* **VLAN 50 (Admins) :** Accès total (Any to Any) pour l'administration complète de l'infrastructure IT.
* **VLAN 30 (Sales) :** Isolé. Autorisé à accéder uniquement à Internet et au ServerWeb HTTP/HTTPS (`192.168.10.200`). Interdiction stricte de joindre les autres serveurs ou VLANs.
* **VLAN 20 (Production) :** Autorisé à accéder aux applications métiers sur Tomcat (`192.168.10.20` port 8080) et MySQL (port 3306).
* **VLAN 40 (Management) :** Autorisé à manager les équipements réseau (pfSense, Switchs).

### 2.2. IDS/IPS Périmétrique & L2
* **Sécurité L2 :** Déploiement du `Native VLAN 40` sur tous les liens Trunks pour mitiger les attaques de VLAN Hopping (Saut de VLAN).
* **IDS/IPS (Snort) :** Déploiement du package Snort sur les interfaces WAN/LAN des pfSense avec les règles *Emerging Threats (ET Open)* et *Snort VRT*. Activation du mode "Block Offenders" (IPS) pour bloquer automatiquement les scans de ports et exploits web.

---

## 🧰 3. Environnement de Laboratoire (Prérequis)

**Hyperviseurs & Simulateurs**
* GNS3 (Client) + GNS3 VM active.
* VMware Workstation (Hébergement des serveurs et de la GNS3 VM).

**Images Réseau (GNS3)**
* Routeurs ISP : Image IOU L3 (`i86bi-linux-l3-jk9s-15.0.1.bin`).
* Switchs Distribution L3 : Image IOU L2 Adventerprise (`i86bi-linux-l2-adventerprisek9-15.1a.bin`).
* Switchs Accès L2 : Image IOU L2 IPBase (`i86bi-linux-l2-ipbasek9-15.1a.bin`).
* Pare-feux : Appliance pfSense (Package Snort disponible via le gestionnaire de paquets).
* WAN : Nœuds NAT GNS3 pour connecter les ISP à l'Internet réel.

**Machines Virtuelles (VMware bridgées via GNS3)**
* ADDS+DNS : Windows Server 2025 Standard (Desktop Experience).
* ServerWeb & Tomcat+MySQL : 2x Ubuntu Server 24.04 (Standard, CLI uniquement).
* TrueNAS : TrueNAS CORE (Interface Web).

---

## 🚀 4. Plan d'Exécution Détaillé (Roadmap)

### 📂 Phase 1 : Topologie et Couche 2 (Switching L2)
*Objectif : Créer la fondation physique et logique interne.*
* Placer et câbler tous les nœuds sur GNS3 selon la matrice des ports.
* Créer les VLANs (10, 20, 30, 40, 50) sur les switchs Accès et Distribution.
* Configurer les ports d'accès (`switchport mode access`) vers les terminaux et serveurs.
* Configurer les liaisons Trunks 802.1Q inter-switchs (`allowed vlan 10,20,30,40,50`).
* Sécuriser les Trunks avec le Native VLAN (`switchport trunk native vlan 40`).
* Activer Rapid-PVST+ et forcer les priorités Root selon la stratégie de charge.
📝 *Lien : [[1. Config_Access_Switches]]*

### 📂 Phase 2 : Routage Interne, Redondance et ACLs (Couche 3)
*Objectif : Assurer le routage, la tolérance aux pannes L3 et le filtrage interne.*
* Activer le routage IP sur Distribution-1 et Distribution-2.
* Configurer les SVI (Interfaces VLAN .252 et .253).
* Déployer VRRP pour les passerelles virtuelles (.254) avec gestion du mode `preempt`.
* Configurer les interfaces physiques L3 vers les pfSense.
* Déployer OSPF Area 0 entre les cœurs et annoncer les réseaux locaux.
* Sécurité L3 : Créer les ACLs étendues selon la politique de sécurité et les appliquer en entrée (`in`) sur les SVI ciblées.
📝 *Lien : [[2. Config_Distribution_OSPF_VRRP_ACL]]*

### 📂 Phase 3 : Pare-feux, HA, Multi-WAN et IDS (pfSense)
*Objectif : Sécuriser le périmètre, gérer les sorties Internet et détecter les attaques.*
* Configurer les IP statiques, le Gateway Group (Failover ISP) et le NAT Outbound.
* Mettre en place la Haute Disponibilité (VIP CARP + Sync XMLRPC pfSense-Master ↔ pfSense-Slave).
* Installer le package Snort via le Package Manager.
* Configurer Snort sur les interfaces (Global Settings, Updates, Rulesets) et activer le blocage (Block Offenders).
📝 *Lien : [[3. Config_pfSense_CARP_Snort]]*

### 📂 Phase 4 : Déploiement des Services Applicatifs
*Objectif : Rendre le réseau fonctionnel pour l'entreprise.*
* Fixer l'adressage IP statique et DNS des 4 VMs serveurs.
* Promouvoir l'AD DS (`computime.local`) et configurer les enregistrements A DNS (ServerWeb, Tomcat, NAS).
* Déployer les services Web (Apache), Applicatifs (Tomcat/Java) et BDD (MySQL).
* Initialiser le NAS (TrueNAS) avec un partage SMB géré par l'AD.
📝 *Lien : [[4. Config_Serveurs_Applicatifs]]*

### 📂 Phase 5 : VPN Distant et Tests de Validation Globaux
*Objectif : Finaliser l'accès externe et valider le plan de continuité d'activité (PCA).*
* Configurer le serveur OpenVPN (UDP 1194, CA, Certificats) et exporter le profil client.
* **Test Haute Disponibilité :** Éteindre ISP1 puis pfSense-Master puis Distribution-1 et vérifier la continuité des pings (Failover WAN, CARP, VRRP, OSPF).
* **Test ACL L3 :** Vérifier qu'un ping depuis PC3 (VLAN30) vers le serveur TrueNAS (VLAN10) est bien rejeté par le switch de distribution (Destination Unreachable).
* **Test Snort IDS :** Depuis le client OpenVPN ou Internet, lancer un scan Nmap agressif vers l'IP publique. Vérifier dans les logs (Services > Snort > Alerts) que l'IP a été détectée et bloquée.
📝 *Lien : [[5. Rapport_Tests_Validation_Securite]]*