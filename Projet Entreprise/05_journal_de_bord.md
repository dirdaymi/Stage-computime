# 05 — Journal de bord technique
## Infrastructure Réseau d'Entreprise Virtualisée — v2.0
> Stage : Conception, déploiement et sécurisation sous GNS3 + pfSense + Cisco L3
> Établissement : Mundiapolis · Spécialité visée : Sécurité & Gestion des Risques
>
> **Instructions :** Compléter ce journal au fil de l'eau, idéalement chaque jour de travail.
> Ne pas attendre la fin d'une phase pour noter les problèmes et solutions — c'est la matière première du rapport de stage.

---

## Informations générales

| Champ | Valeur |
|-------|--------|
| Stagiaire | |
| Encadrant(e) | |
| Période du stage | Du _______ au _______ |
| Environnement hôte | OS : _______ · RAM : _______ · CPU : _______ |
| Version GNS3 | |
| Version GNS3 VM | |
| Date de début du journal | |

---

## Décisions d'architecture (à remplir en Phase 1)

> Consigner ici les choix structurants faits en début de projet, avec leur justification. Ces éléments seront directement réutilisables dans le chapitre "Conception" du rapport.

| Décision | Choix retenu | Alternative écartée | Justification |
|----------|-------------|--------------------|--------------:|
| Hyperviseur GNS3 VM | VMware Workstation | VirtualBox | Meilleures performances réseau |
| Firewall | pfSense CE | OPNsense | Meilleur support GNS3, documentation riche |
| PKI | Easy-RSA 3 | Windows CA | Légèreté, indépendance, standard OpenVPN |
| Supervision | Zabbix + Grafana | Nagios | Interface moderne, intégration SNMP native |
| OS serveurs Linux | Ubuntu Server 22.04 | Debian 12 | LTS, compatibilité Zabbix officielle |
| Routage inter-VLAN | Switch L3 Cisco (SVI) | Router-on-a-Stick pfSense | Décharge pfSense, plus réaliste en entreprise |

---

## Semaine 1 — Analyse et préparation

**Dates :** du _______ au _______
**Phase :** Phase 1

### Objectifs
- [ ] Rédiger le cahier des besoins
- [ ] Valider le schéma réseau v2.0
- [ ] Télécharger toutes les images
- [ ] Initialiser le dépôt Git

### Journal des activités

| Date | Durée | Activité | Notes |
|------|-------|----------|-------|
| | | | |
| | | | |

### Problèmes rencontrés et solutions

```
Problème : 
Solution : 
Référence / source : 
```

### Commandes / configurations importantes

```bash
# Exemple : initialisation Git
git init stage-techcorp
git add .
git commit -m "Phase 1 : cahier des besoins et schéma réseau v2.0"
```

### Livrables produits
- [ ] `cahier_des_besoins.md`
- [ ] Schéma réseau v2.0 (draw.io)
- [ ] Dépôt Git initialisé

### Bilan et points d'attention pour la semaine suivante
> 

---

## Semaine 2 — Environnement GNS3

**Dates :** du _______ au _______
**Phase :** Phase 2

### Objectifs
- [ ] Installer GNS3 + GNS3 VM
- [ ] Importer toutes les images
- [ ] Créer la topologie
- [ ] Vérifier le démarrage de tous les nœuds

### Journal des activités

| Date | Durée | Activité | Notes |
|------|-------|----------|-------|
| | | | |
| | | | |

### Problèmes rencontrés et solutions

```
Problème : 
Solution : 
Référence / source : 
```

### Commandes / configurations importantes

```bash
# Vérifier que la virtualisation est active
grep -c vmx /proc/cpuinfo  # Linux hôte
```

### Livrables produits
- [ ] Fichier `.gns3` fonctionnel
- [ ] Screenshot topologie GNS3
- [ ] Commit Git "Phase 2 : topologie de base"

### Bilan
> 

---

## Semaine 3–4 — Segmentation VLAN Cisco L3

**Dates :** du _______ au _______
**Phase :** Phase 3

### Objectifs
- [ ] VLANs 10, 20, 30, 40, 99 configurés
- [ ] SVI et trunks actifs
- [ ] ACL Cisco en place
- [ ] Tests de connectivité et isolation validés

### Journal des activités

| Date | Durée | Activité | Notes |
|------|-------|----------|-------|
| | | | |
| | | | |

### Configuration Cisco Switch — commandes clés

```
! Création des VLANs
vlan 10
 name ADMIN
vlan 20
 name USERS
vlan 30
 name SERVERS
vlan 40
 name GUESTS
vlan 99
 name MGMT

! SVI (interfaces L3)
interface Vlan10
 ip address 192.168.10.1 255.255.255.0
 no shutdown
! (répéter pour V20, V30, V40, V99)

! Port access VLAN ADMIN
interface GigabitEthernet0/1
 switchport mode access
 switchport access vlan 10

! Trunk vers pfSense
interface GigabitEthernet0/0
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,99

! ACL — bloquer GUESTS vers LAN
ip access-list extended BLOCK_GUESTS
 deny   ip 192.168.40.0 0.0.0.255 192.168.10.0 0.0.0.255
 deny   ip 192.168.40.0 0.0.0.255 192.168.20.0 0.0.0.255
 deny   ip 192.168.40.0 0.0.0.255 192.168.30.0 0.0.0.255
 permit ip any any
interface Vlan40
 ip access-group BLOCK_GUESTS in
```

### Problèmes rencontrés et solutions

```
Problème : 
Solution : 
```

### Tests de validation

| Test | Commande | Résultat attendu | Résultat obtenu |
|------|----------|-----------------|-----------------|
| Ping V10 → V20 | `ping 192.168.20.1 source vlan10` | OK | |
| Ping V40 → V10 | `ping 192.168.10.1 source vlan40` | Bloqué | |
| SVI V30 active | `show ip interface brief` | Up/Up | |
| Trunk actif | `show interfaces trunk` | VLAN 10,20,30,40,99 | |

### Livrables produits
- [ ] `configs/cisco-switch.txt` (export `show run`)
- [ ] Tableau d'adressage finalisé
- [ ] Commit Git "Phase 3 : VLANs et ACL Cisco"

---

## Semaine 5–6 — pfSense Deny by Default

**Dates :** du _______ au _______
**Phase :** Phase 4

### Objectifs
- [ ] Toutes les interfaces pfSense configurées
- [ ] 11 règles firewall saisies et testées
- [ ] Snort installé et actif
- [ ] Backup pfSense sauvegardé

### Configuration pfSense — sub-interfaces VLAN

```
Interfaces → Assignments → VLANs
  Parent: em1 (interface LAN/Trunk)
  VLAN Tag: 10, 20, 30, 40, 99
  Description: ADMIN, USERS, SERVERS, GUESTS, MGMT
```

### Problèmes rencontrés et solutions

```
Problème : 
Solution : 
```

### Livrables produits
- [ ] `configs/pfsense-backup.xml`
- [ ] Rapport de tests de filtrage
- [ ] Commit Git "Phase 4 : pfSense Deny by Default"

---

## Semaine 7–8 — Active Directory et GPO

**Dates :** du _______ au _______
**Phase :** Phase 5

### Objectifs
- [ ] Domaine `techcorp.local` promu
- [ ] Structure OU créée
- [ ] 5 GPO définies et liées
- [ ] Postes joints, GPO validées avec `gpresult`

### GPO créées

| Nom GPO | Lien OU | Paramètres clés |
|---------|---------|-----------------|
| GPO-Securite-Base | techcorp.local | Mdp 10 car, complexité, expiration 90j |
| GPO-Verrouillage | techcorp.local | Inactivité 5 min |
| GPO-Restrictions-Users | Employes | USB bloqué, CMD restreint |
| GPO-Certificats | techcorp.local | CA TechCorp dans magasin de confiance |
| GPO-Fond-Ecran | Employes | Fond d'écran entreprise |

### Problèmes rencontrés et solutions

```
Problème : 
Solution : 
```

### Livrables produits
- [ ] Export GPO (backup GPMC)
- [ ] Captures `gpresult /R`
- [ ] Commit Git "Phase 5 : AD et GPO"

---

## Semaine 9–10 — Services Linux

**Dates :** du _______ au _______
**Phase :** Phase 6

### Configuration Apache DMZ (192.168.50.10) — mémo

```bash
apt install apache2 ufw fail2ban -y

# Activer HTTPS
a2enmod ssl rewrite headers
a2ensite default-ssl

# Redirection HTTP → HTTPS
# Dans /etc/apache2/sites-available/000-default.conf :
# RewriteEngine On
# RewriteRule ^ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]

# UFW
ufw allow 443/tcp
ufw allow 80/tcp
ufw enable
```

### Configuration MySQL (192.168.30.20) — mémo

```bash
apt install mysql-server ufw -y
mysql_secure_installation

# Créer utilisateur dédié
CREATE USER 'appuser'@'192.168.30.30' IDENTIFIED BY 'MotDePasseFort!';
GRANT SELECT, INSERT, UPDATE ON techcorp_db.* TO 'appuser'@'192.168.30.30';

# Bind sur IP SERVERS uniquement
# /etc/mysql/mysql.conf.d/mysqld.cnf :
# bind-address = 192.168.30.20
```

### Problèmes rencontrés et solutions

```
Problème : 
Solution : 
```

### Livrables produits
- [ ] Documentation services
- [ ] Tests d'accès par zone
- [ ] Commit Git "Phase 6 : services Linux"

---

## Semaine 11 — PKI et TLS

**Dates :** du _______ au _______
**Phase :** Phase 7

### Commandes Easy-RSA — mémo complet

```bash
# Installer Easy-RSA
apt install easy-rsa -y
make-cadir ~/techcorp-pki
cd ~/techcorp-pki

# Initialiser
./easyrsa init-pki

# Créer la CA racine
./easyrsa build-ca nopass
# CN : TechCorp-CA

# Certificat Apache DMZ
./easyrsa gen-req apache-dmz nopass
./easyrsa sign-req server apache-dmz

# Certificat Tomcat DMZ
./easyrsa gen-req tomcat-dmz nopass
./easyrsa sign-req server tomcat-dmz

# Certificat Apache Interne
./easyrsa gen-req apache-interne nopass
./easyrsa sign-req server apache-interne

# Certificat client VPN
./easyrsa gen-req vpn-client01 nopass
./easyrsa sign-req client vpn-client01

# Vérification
openssl verify -CAfile pki/ca.crt pki/issued/apache-dmz.crt
```

### Problèmes rencontrés et solutions

```
Problème : 
Solution : 
```

### Livrables produits
- [ ] `pki/ca.crt` (CA racine)
- [ ] Certificats serveurs émis
- [ ] Rapport `testssl.sh`
- [ ] Capture TLS handshake (`.pcap`)
- [ ] Commit Git "Phase 7 : PKI TechCorp et TLS"

---

## Semaine 12 — VPN OpenVPN

**Dates :** du _______ au _______
**Phase :** Phase 8

### Problèmes rencontrés et solutions

```
Problème : 
Solution : 
```

### Livrables produits
- [ ] Captures VPN (tunnel chiffré)
- [ ] Fichier `.ovpn` client exporté
- [ ] Guide connexion client
- [ ] Commit Git "Phase 8 : OpenVPN"

---

## Semaine 13 — Supervision Zabbix + Grafana

**Dates :** du _______ au _______
**Phase :** Phase 9

### Problèmes rencontrés et solutions

```
Problème : 
Solution : 
```

### Livrables produits
- [ ] Screenshots dashboards Grafana
- [ ] Configuration Syslog-ng
- [ ] Alerte Zabbix configurée
- [ ] Commit Git "Phase 9 : supervision Zabbix+Grafana"

---

## Semaine 14 — Analyse Wireshark

**Dates :** du _______ au _______
**Phase :** Phase 10

### Captures à produire

| Fichier | Filtre utilisé | Scénario | Observations |
|---------|---------------|---------|-------------|
| `dhcp.pcap` | `bootp` | Attribution IP VLAN20 | |
| `dns.pcap` | `dns` | Résolution `techcorp.local` | |
| `http-vs-https.pcap` | `http or tls` | Comparaison clair/chiffré | |
| `tls-handshake.pcap` | `tls.handshake` | Négociation TLS 1.3 | |
| `vpn-tunnel.pcap` | `udp.port == 1194` | Tunnel VPN chiffré | |
| `icmp-blocage.pcap` | `icmp` | VLAN40 → VLAN10 bloqué | |
| `kerberos.pcap` | `kerberos` | Auth AD domaine | |

### Livrables produits
- [ ] 7 fichiers `.pcap` annotés
- [ ] Rapport d'analyse Wireshark (`docs/analyse_wireshark.md`)
- [ ] Commit Git "Phase 10 : captures Wireshark"

---

## Semaine 15 — Tests et validation finale

**Dates :** du _______ au _______
**Phase :** Phase 11

### Résultats des tests

> Compléter la colonne "Résultat obtenu" dans la grille du fichier `04_suivi_evaluation.md`

### Correctifs appliqués

| Test échoué | Cause identifiée | Correctif | Nouvelle vérification |
|------------|-----------------|-----------|----------------------|
| | | | |

### Livrables produits
- [ ] Grille de tests complétée (Phase 11)
- [ ] Rapport de validation final
- [ ] Commit Git "Phase 11 : tests finaux — projet complet"
- [ ] Tag Git : `git tag v2.0-final`

---

## Synthèse finale du journal

### Ce qui a le mieux fonctionné

> 

### Difficultés majeures et solutions retenues

> 

### Ce que j'aurais fait différemment

> 

### Compétences développées

> 

### Lien avec la spécialité Sécurité & Gestion des Risques

> 
