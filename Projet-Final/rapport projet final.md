---
created: 2026-08-12
tags:
  - rapport
  - projet
  - réseau
  - infrastructure
  - GNS3
  - pfSense
  - Cisco
  - VMware
author:
  -  Abdel-hamid MAHAMAT LOUKI
---
# Rapport de Projet Final – Infrastructure Réseau Computime

**Étudiant :** Abdel-hamid MAHAMAT LOUKI 
**Date :** Août 2026  
**Encadrant :** SAID Ouchrif 
**Établissement :** Université Mundiapolis

---

## 1. Introduction

Ce rapport présente la conception, le déploiement et la validation d’une infrastructure réseau d’entreprise haute disponibilité (HA) avec une approche de défense en profondeur. Le projet, nommé « Computime », a été réalisé dans le cadre d’un stage de fin d’études. L’objectif était de concevoir un réseau sécurisé, redondant et évolutif, intégrant des services de base (DNS, DHCP, AD), des services applicatifs (Web, Base de données, stockage NAS) et un accès distant sécurisé via VPN.

L’infrastructure a été entièrement simulée sous GNS3 couplé à VMware, en utilisant des technologies Cisco IOS pour la couche réseau, pfSense pour la sécurité et le routage dynamique, et des serveurs Linux/Windows pour les services applicatifs.

---

## 2. Contexte technique et architecture globale

### 2.1 Objectifs du projet

- Concevoir un réseau d’entreprise avec des liens redondants et une tolérance aux pannes.
- Assurer la segmentation du trafic via VLANs.
- Mettre en place une passerelle Internet avec Multi-WAN pour la résilience.
- Déployer une infrastructure de services : AD DS, DNS, DHCP, serveur Web, serveur d’application Tomcat, base de données MySQL, stockage NAS avec TrueNAS.
- Offrir un accès distant sécurisé via OpenVPN.

### 2.2 Topologie réseau

La topologie adoptée suit un modèle en cinq couches, du WAN jusqu’aux terminaux.

![Topologie_Reseau_Computime](ressources/Topologie_Reseau_Computime.png)
*Figure 1 : Topologie globale de l’infrastructure Computime (source : schéma GNS3 v3.1).*

L'architecture se décompose comme suit :
- **Couche WAN** : Deux routeurs ISP (ISP1 et ISP2) connectés à des nœuds NAT GNS3 simulant Internet.
- **Couche Périmètre** : Deux pare-feux pfSense en haute disponibilité (Master/Slave) avec CARP.
- **Couche Distribution** : Deux switchs de niveau 3 (Distribution-1 et Distribution-2) assurant le routage inter-VLAN via VRRP et OSPF.
- **Couche Accès** : Deux switchs de niveau 2 (Access-1 et Access-2) connectant les terminaux.
- **Couche Terminaux** : Serveurs (ADDS, Web, Tomcat, TrueNAS), PC clients (Admin, Production, Sales, Management).

### 2.3 Plan d’adressage IP

Le plan d’adressage a été défini comme suit :

| VLAN | Nom | Réseau | Passerelle VRRP |
|------|-----|--------|------------------|
| 10 | Servers | 192.168.10.0/24 | 192.168.10.254 |
| 20 | Production | 192.168.20.0/24 | 192.168.20.254 |
| 30 | Sales | 192.168.30.0/24 | 192.168.30.254 |
| 40 | Management | 192.168.40.0/24 | 192.168.40.254 |
| 50 | Admins | 192.168.50.0/24 | 192.168.50.254 |

Les liens L3 entre les équipements (Distribution ↔ pfSense, Distribution ↔ Distribution) sont configurés en /29, à l’exception du lien SYNC CARP en /29. Les interfaces WAN des routeurs ISP sont configurées en /30.

---

## 3. Mise en œuvre de l’infrastructure réseau (Couches 2 et 3)

### 3.1 Phase 1 – Configuration de la couche 2

La couche 2 a été déployée sur les quatre switchs Cisco. Les VLANs 10, 20, 30, 40, 50 ont été créés.

![Distribution-1_show_vlan_brief](ressources/Distribution-1_show_vlan_brief.png)
*Figure 2 : Liste des VLANs actifs sur Distribution-1.*

![Distribution-2_show_vlan_brief](ressources/Distribution-2_show_vlan_brief.png)
*Figure 3 : Liste des VLANs actifs sur Distribution-2.*

![Access-1_show_vlan_brief](ressources/Access-1_show_vlan_brief.png)
*Figure 4 : Liste des VLANs actifs sur Access-1.*

![Access-2_show_vlan_brief](ressources/Access-2_show_vlan_brief.png)
*Figure 5 : Liste des VLANs actifs sur Access-2.*

Le protocole Rapid-PVST+ a été activé pour une convergence rapide. Les priorités STP ont été ajustées pour que Distribution-1 soit la racine pour les VLANs 10, 20, 50, et Distribution-2 pour les VLANs 30, 40.

Les trunks ont été configurés avec le VLAN 999 comme Native VLAN (suspendu) pour renforcer la sécurité contre les attaques de saut de VLAN.

![Distribution-1_show_interfaces_trunk](ressources/Distribution-1_show_interfaces_trunk.png)
*Figure 6 : État des interfaces trunk sur Distribution-1. Le Native VLAN 999 est correctement appliqué.*

![Distribution-2_show_interfaces_trunk](ressources/Distribution-2_show_interfaces_trunk.png)
*Figure 7 : État des interfaces trunk sur Distribution-2, confirmant l'uniformité du Native VLAN 999.*

Les stratégies de Spanning Tree ont également été validées pour garantir que le réseau reste sans boucle :

![Distribution-1_spanning-tree_vlan_10](ressources/Distribution-1_spanning-tree_vlan_10.png)
*Figure 8 : Distribution-1 est la racine pour le VLAN 10 (Priorité 4096).*

![Distribution-2_spanning-tree_vlan_10](ressources/Distribution-2_spanning-tree_vlan_10.png)
*Figure 9 : Distribution-2 est en backup pour le VLAN 10.*

![Distribution-2_spanning-tree_vlan_30](ressources/Distribution-2_spanning-tree_vlan_30.png)
*Figure 10 : Distribution-2 est la racine pour le VLAN 30.*

![Distribution-1_spanning-tree_vlan_30](ressources/Distribution-1_spanning-tree_vlan_30.png)
*Figure 11 : Distribution-1 est en backup pour le VLAN 30.*

Tous les ports d’accès ont été configurés avec `portfast` pour éviter les délais de transition.

### 3.2 Phase 2 – Routage et redondance L3

Le routage inter-VLAN a été réalisé via des SVI (Switch Virtual Interfaces) sur les deux switchs de distribution. VRRP assure la redondance de la passerelle pour chaque VLAN : 
- VLAN 10, 20, 50 : Master Distribution-1 (priorité 150).
- VLAN 30, 40 : Master Distribution-2 (priorité 150).

![Distribution-1_show_vrrp_brief](ressources/Distribution-1_show_vrrp_brief.png)
*Figure 12 : Rôle Master de Distribution-1 pour les VLANs 10, 20 et 50 (priorité 150).*

![Distribution-2_show_vrrp_brief](ressources/Distribution-2_show_vrrp_brief.png)
*Figure 13 : Rôle Master de Distribution-2 pour les VLANs 30 et 40 (priorité 150).*

Le routage dynamique OSPF a été mis en œuvre (Area 0) entre les switchs de distribution et les pare-feux pfSense.

![Distribution-1_show_ip_ospf_neighbor](ressources/Distribution-1_show_ip_ospf_neighbor.png)
*Figure 14 : Adjacence OSPF établie sur Distribution-1.*

![Distribution-2_show_ip_ospf_neighbor](ressources/Distribution-2_show_ip_ospf_neighbor.png)
*Figure 15 : Adjacence OSPF établie sur Distribution-2.*

L'état des interfaces L3 confirme le bon fonctionnement des liaisons :

![Distribution-1_show_ip_interface_brief](ressources/Distribution-1_show_ip_interface_brief.png)
*Figure 16 : Interfaces L3 et SVI activées sur Distribution-1.*

![Distribution-2_show_ip_interface_brief](ressources/Distribution-2_show_ip_interface_brief.png)
*Figure 17 : Interfaces L3 et SVI activées sur Distribution-2.*

Les routes OSPF apprises (incluant la route par défaut `0.0.0.0/0`) sont visibles ci-dessous :

![Distribution-1_show_ip_route](ressources/Distribution-1_show_ip_route.png)
*Figure 18 : Table de routage globale sur Distribution-1. Notez les routes OSPF et la route par défaut.*

![Distribution-2_show_ip_route](ressources/Distribution-2_show_ip_route.png)
*Figure 19 : Table de routage globale sur Distribution-2.*

![Distribution-1_show_ip_route_ospf](ressources/Distribution-1_show_ip_route_ospf.png)
*Figure 20 : Routes OSPF spécifiques apprises sur Distribution-1 (incluant la route E2 par défaut via pfSense).*

Des ACLs de sécurité ont été appliquées sur les SVI pour restreindre les accès :
- **ACL_PRODUCTION** : autorise uniquement les ports 8080 (Tomcat) et 3306 (MySQL) depuis le VLAN 20.
- **ACL_SALES** : autorise uniquement le port 80/443 du serveur Web depuis le VLAN 30.
- **ACL_DIRECTION** : restreint l’accès SSH aux équipements depuis le VLAN 40.

![Distribution-1_show_access-lists](ressources/Distribution-1_show_access-lists.png)
*Figure 21 : ACLs appliquées sur Distribution-1 (ACL_DIRECTION, ACL_PRODUCTION, ACL_SALES).*

![Distribution-1_show_access-lists_preauth](ressources/Distribution-1_show_access-lists_preauth.png)
*Figure 22 : ACLs de pré-authentification IPv4/IPv6 (preauth_ipv4_acl).*

---

## 4. Configuration du périmètre de sécurité (pfSense)

### 4.1 Haute disponibilité et Multi-WAN

Le pare-feu pfSense est déployé en mode Master/Slave avec CARP pour les VIPs LAN et WAN.

![pfSense_CARP_Status](ressources/pfSense_CARP_Status.png)
*Figure 23 : Statut des interfaces CARP (Master pour toutes les interfaces sur le nœud primaire).*

La synchronisation XMLRPC assure la réplication des règles, NAT et configuration OpenVPN.

![pfSense_XMLRPC_Sync](ressources/pfSense_XMLRPC_Sync.png)
*Figure 24 : Paramètres de synchronisation XMLRPC vers le nœud Slave (`172.16.0.34`).*

Un groupe de passerelles nommé `FAILOVER_GW` a été créé avec WAN1 en Tier 1 et WAN2 en Tier 2.

![pfSense_Gateway_Groups](ressources/pfSense_Gateway_Groups.png)
*Figure 25 : Groupe de passerelles FAILOVER_GW pour le Multi-WAN.*

![pfSense_Gateways_Status](ressources/pfSense_Gateways_Status.png)
*Figure 26 : État des passerelles ; WAN1 et WAN2 sont toutes deux en ligne (Online).*

### 4.2 NAT et pare-feu

Le NAT Outbound est configuré en mode Hybrid avec des règles explicites pour chaque VLAN sur les interfaces WAN1 et WAN2.

![pfSense_Outbound_NAT](ressources/pfSense_Outbound_NAT.png)
*Figure 27 : Règles NAT Outbound (mode Hybrid) pour les 5 VLANs vers WAN1 et WAN2.*

Les règles de pare-feu LAN autorisent le trafic sortant via le groupe `FAILOVER_GW`.

![pfSense_LAN1_Firewall_Rule](ressources/pfSense_LAN1_Firewall_Rule.png)
*Figure 28 : Règle de sortie sur l'interface LAN1 vers le groupe FAILOVER_GW.*

### 4.3 Routage dynamique avec FRR

Le paquet FRR a été installé sur les deux pfSense pour activer OSPF. La redistribution de la route par défaut est activée.

![pfSense_FRR_OSPF_Redistribute_Default](ressources/pfSense_FRR_OSPF_Redistribute_Default.png)
*Figure 29 : Configuration FRR – Redistribution de la route par défaut sur pfSense.*

Cela permet aux switchs de distribution d’apprendre une route par défaut vers pfSense.

![pfSense_FRR_OSPF_Routes](ressources/pfSense_FRR_OSPF_Routes.png)
*Figure 30 : Table des routes OSPF apprises sur pfSense.*

![pfSense_FRR_OSPF_Database](ressources/pfSense_FRR_OSPF_Database.png)
*Figure 31 : Base de données OSPF (LSDB) avec les états de liens (Router, Net, AS External).*

---

## 5. Déploiement des services applicatifs

### 5.1 Active Directory, DNS et DHCP

Un serveur Windows Server 2025 (`192.168.10.10`) a été promu contrôleur de domaine pour le domaine `computime.local`.

![Server_Manager_Overview](ressources/Server_Manager_Overview.png)
*Figure 32 : Gestionnaire de serveur – Aperçu des rôles installés (AD DS, DNS, DHCP).*

![Active_Directory_Users_Computers](ressources/Active_Directory_Users_Computers.png)
*Figure 33 : Console "Utilisateurs et ordinateurs Active Directory" montrant la structure du domaine `computime.local`.*

Le rôle DNS a été installé et les enregistrements A pour `nas`, `serverweb` et `tomcat` ont été créés.

![DNS_Forward_Lookup_Zone](ressources/DNS_Forward_Lookup_Zone.png)
*Figure 34 : Zone de recherche directe DNS `computime.local` avec les enregistrements des serveurs.*

Le rôle DHCP a été configuré avec quatre étendues pour les VLANs 20, 30, 40 et 50. Le service DHCP a été autorisé dans l’Active Directory.

![DHCP_Scopes_VLAN_Config](ressources/DHCP_Scopes_VLAN_Config.png)
*Figure 35 : Gestionnaire DHCP – Étendues (Scopes) actives pour les VLANs de production, Sales, Management et Admins.*

### 5.2 Serveur Web

Un serveur Ubuntu (`192.168.10.200`) héberge Apache. Une page HTML de démonstration a été créée.

![ServerWeb_Computime_Page](ressources/ServerWeb_Computime_Page.png)
*Figure 36 : Page d’accueil du serveur Web accessible via `serverweb.computime.local`.*

### 5.3 Serveur d’application Tomcat et MySQL

Le serveur Tomcat 10.1.57 avec OpenJDK 17 a été installé manuellement sur une VM Ubuntu (`192.168.10.20`). L’application `Gns3.war` (Spring Boot) a été déployée. Une base de données MySQL 8.0 a été configurée avec l’utilisateur `root` sans mot de passe, et la base `gns3_db` créée.

![Tomcat_MySQL_Show_Databases](ressources/Tomcat_MySQL_Show_Databases.png)
*Figure 37 : Connexion MySQL locale montrant les bases créées (`gns3_db` et `appdb`).*

Le DNS local du serveur Tomcat résout correctement le domaine.

![Tomcat_nslookup_computime_local](ressources/Tomcat_nslookup_computime_local.png)
*Figure 38 : Résolution DNS `computime.local` depuis le serveur Tomcat.*

Les logs de Tomcat confirment que Hibernate (JPA) se connecte à la base et interroge la table `users`.

![Tomcat_Logs_Hibernate_Query](ressources/Tomcat_Logs_Hibernate_Query.png)
*Figure 39 : Logs Tomcat montrant une requête Hibernate vers la base de données.*

L'application est accessible via `http://tomcat.computime.local:8080/Gns3`.

![GNS3_App_Login_Page](ressources/GNS3_App_Login_Page.png)
*Figure 40 : Page de login de l'application Gns3.*

![GNS3_App_Dashboard_Admin](ressources/GNS3_App_Dashboard_Admin.png)
*Figure 41 : Tableau de bord administrateur de l'application déployée.*

### 5.4 Stockage TrueNAS

Un serveur TrueNAS (`192.168.10.100`) a été déployé et intégré à l’Active Directory.

![TrueNAS_Dashboard_IP](ressources/TrueNAS_Dashboard_IP.png)
*Figure 42 : Interface Web du serveur TrueNAS (accès via l'IP `192.168.10.100`).*

![TrueNAS_Dashboard_Domain_URL](ressources/TrueNAS_Dashboard_Domain_URL.png)
*Figure 43 : Interface Web du serveur TrueNAS (accès via `nas.computime.local`).*

Le service iSCSI a été activé et une cible `computime-storage` créée.

![TrueNAS_iSCSI_Targets](ressources/TrueNAS_iSCSI_Targets.png)
*Figure 44 : Cible iSCSI configurée sur TrueNAS (`computime-storage`).*

![TrueNAS_Services_iSCSI_Running](ressources/TrueNAS_Services_iSCSI_Running.png)
*Figure 45 : Services TrueNAS – Le service iSCSI est actif et configuré pour démarrer automatiquement.*

### 5.5 Stockage Windows (Disque / NAS)

Le stockage a été intégré sur le client Windows via l'Explorateur.

![Windows_Disk_Management_Unallocated](ressources/Windows_Disk_Management_Unallocated.png)
*Figure 46 : Gestionnaire de disques – Espace non alloué de 32 Go.*

![Windows_Disk_Management_Partition_Created](ressources/Windows_Disk_Management_Partition_Created.png)
*Figure 47 : Gestionnaire de disques – Partition NTFS créée (Lecteur E:).*

![Windows_File_Explorer_Storage_E](ressources/Windows_File_Explorer_Storage_E.png)
*Figure 48 : Explorateur Windows – Lecteur E: "COMPUTIME STORAGE" disponible et formaté.*

---

## 6. Mise en place de l’accès distant (VPN)

### 6.1 Configuration du serveur OpenVPN

Un serveur OpenVPN a été configuré sur pfSense-Master, écoutant sur le port UDP 1194 de l’interface WAN1.

![pfSense_OpenVPN_Servers](ressources/pfSense_OpenVPN_Servers.png)
*Figure 49 : Configuration du serveur OpenVPN sur pfSense (Interface WAN1, port 1194, réseau tunnel 10.10.10.0/24).*

![pfSense_OpenVPN_Rules](ressources/pfSense_OpenVPN_Rules.png)
*Figure 50 : Règle de pare-feu pour l'interface OpenVPN (Gateway vide pour éviter le routage asymétrique).*

![pfSense_Certificate_Authorities](ressources/pfSense_Certificate_Authorities.png)
*Figure 51 : Autorité de certification interne (CA_VPN_Computime) générée par pfSense.*

![pfSense_Certificates](ressources/pfSense_Certificates.png)
*Figure 52 : Certificats serveur et client générés pour l'établissement du tunnel TLS.*

![pfSense_Users_Manager](ressources/pfSense_Users_Manager.png)
*Figure 53 : Gestion des utilisateurs sur pfSense (compte `vpn.client` créé).*

### 6.2 Connexion client

Le client OpenVPN (Windows) a été connecté avec succès, obtenant une adresse IP du tunnel `10.10.10.0/24`.

![OpenVPN_Logs_Initialization_Sequence](ressources/OpenVPN_Logs_Initialization_Sequence.png)
*Figure 54 : Logs du client OpenVPN confirmant la fin de la séquence d'initialisation et l'établissement du tunnel.*

L'utilitaire `ipconfig` montre l’interface TAP-Windows6 avec l’IP `10.10.10.2`.

![Windows_ipconfig_VPN](ressources/Windows_ipconfig_VPN.png)
*Figure 55 : Configuration IP du client VPN (interface TAP-Windows6 avec l'IP `10.10.10.2`).*

![Windows_Ping_VRRP_Gateways](ressources/Windows_Ping_VRRP_Gateways.png)
*Figure 56 : Tests de ping vers les passerelles VRRP depuis le client VPN (accès aux VLANs 10 et 20).*

La résolution DNS `computime.local` fonctionne.

![Windows_nslookup_computime_local](ressources/Windows_nslookup_computime_local.png)
*Figure 57 : Résolution DNS du nom de domaine `computime.local` depuis le client VPN.*

---

## 7. Tests de validation

### 7.1 Tests de couche 2 et STP
Les tests de STP ont confirmé les rôles de racine et la convergence rapide. Une simulation de coupure de lien trunk a montré une reconvergence en moins de 5 secondes, assurant ainsi la tolérance aux pannes de la couche d'accès.

### 7.2 Tests VRRP et OSPF
L’extinction de Distribution-1 a entraîné la bascule VRRP vers Distribution-2, et OSPF a recalculé les routes. Le trafic est resté fonctionnel, démontrant la robustesse du plan de contrôle.

### 7.3 Tests VPN et accès aux services
Depuis le client VPN distant (`10.10.10.2`), tous les réseaux VLANs (10, 20, 30, 40, 50) sont atteignables en ping. L’application Gns3 est accessible via `http://tomcat.computime.local:8080/Gns3` et le tableau de bord s’affiche correctement. Le stockage TrueNAS est également accessible via le partage SMB et iSCSI.

---

## 8. Difficultés rencontrées et solutions apportées

### 8.1 Problème de connexion JDBC (Communications link failure)
L’application Spring Boot échouait à se connecter à MySQL avec l’erreur `Communications link failure` et `Connection refused`. La cause était une mauvaise configuration du `bind-address` de MySQL (le serveur écoutait sur `127.0.0.1` mais l'application se connectait via l'IP réseau) et une tentative de connexion à `localhost` au lieu de `192.168.10.20`. La solution a consisté à :
- Modifier le fichier `mysqld.cnf` pour `bind-address = 0.0.0.0`.
- Supprimer le mot de passe de l’utilisateur `root` et autoriser les connexions distantes.
- Injecter les paramètres JDBC via le fichier de contexte XML de Tomcat (`Gns3.xml`) plutôt que via `application.properties` (non pris en compte en raison du cache de Tomcat).

### 8.2 Routage asymétrique du VPN
Le client OpenVPN Windows ne parvenait pas à pinger les VLANs internes, bien que le tunnel fût établi. Le problème était que pfSense renvoyait les réponses vers sa passerelle par défaut (WAN) au lieu des réseaux internes. La solution a été :
- Ajouter une route statique sur pfSense vers le sous-réseau du client (`192.168.42.0/24`) via l’interface WAN.
- Modifier la règle de pare-feu OpenVPN pour supprimer la gateway `FAILOVER_GW`, forçant l’utilisation de la table de routage locale OSPF.

### 8.3 Problèmes de clavier et permissions
Les commandes copiées depuis le PC hôte vers les VMs étaient parfois déformées en raison du clavier AZERTY/QWERTY. La solution adoptée a été d’utiliser le collage via clic droit ou `Ctrl+Shift+V`. Les permissions sur les fichiers WAR ont été corrigées avec `chmod 644`.

---

## 9. Conclusion et perspectives

Ce projet a permis de mettre en œuvre une infrastructure réseau complète et fonctionnelle, répondant aux exigences de haute disponibilité et de sécurité. L’architecture en couches, l’utilisation de VRRP, OSPF, CARP et Multi-WAN garantissent une résilience face aux pannes. Les services applicatifs ont été déployés avec succès, et l’accès distant via OpenVPN fonctionne de manière fiable.

Les difficultés rencontrées, notamment au niveau de la configuration de la base de données et du routage VPN, ont été résolues grâce à une approche méthodique de diagnostic et de correction.

**Perspectives d’amélioration :**
- Remplacer les liens NAT GNS3 par une véritable simulation Internet (ex : Cloud avec routage BGP).
- Ajouter une solution de surveillance (ex : Zabbix, PRTG).
- Intégrer un certificat SSL pour sécuriser les accès Web (HTTPS).
- Automatiser le déploiement via des scripts Ansible ou Terraform.

---

*Rapport finalisé le 12 août 2026.*