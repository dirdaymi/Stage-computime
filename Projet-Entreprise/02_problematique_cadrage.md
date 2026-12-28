# 02 — Problématique et cadrage scientifique
## Infrastructure Réseau d'Entreprise Virtualisée — v2.0
> Stage : Conception, déploiement et sécurisation sous GNS3 + pfSense + Cisco L3
> Établissement : Mundiapolis · Spécialité visée : Sécurité & Gestion des Risques

---

## Problématique retenue

> **Comment concevoir, déployer et sécuriser une infrastructure réseau d'entreprise virtualisée, reposant sur une politique de sécurité structurée (Deny by Default, segmentation DMZ/VLAN, PKI interne), permettant la gestion centralisée des identités, la supervision continue des équipements, et l'accès distant sécurisé, tout en répondant aux exigences d'un référentiel de gestion des risques ?**

---

## Quatre axes structurants

| Axe | Question sous-jacente | Réponse technique dans ce projet |
|-----|----------------------|----------------------------------|
| **Architecture** | Comment segmenter le réseau pour limiter la propagation d'une attaque ? | VLANs, DMZ, VLAN MGMT, Cisco ACL |
| **Identité** | Comment contrôler qui accède à quoi, et depuis où ? | Active Directory, GPO, OpenVPN avec PKI |
| **Confidentialité** | Comment protéger les données en transit contre l'interception ? | TLS 1.3, HSTS, PKI TechCorp-CA, tunnel VPN |
| **Gouvernance** | Comment documenter, superviser et valider les choix de sécurité ? | Zabbix, Syslog-ng, Wireshark, tests Nmap |

---

## Contexte et enjeux

### Pourquoi ce sujet est stratégique

Les entreprises font face à trois défis majeurs qui justifient ce projet :

**1. Surface d'attaque croissante** — multiplication des accès distants (VPN, télétravail), des appareils non gérés (BYOD), des services exposés. La séparation en zones (DMZ / LAN / GUESTS) réduit directement cette surface.

**2. Gestion des identités défaillante** — les comptes mal configurés, les mots de passe faibles et l'absence de politiques centralisées sont à l'origine de la majorité des compromissions internes. Active Directory + GPO y répondent directement.

**3. Manque de visibilité** — sans supervision (logs, SNMP, alertes), un incident peut passer inaperçu pendant des semaines. Le stack Zabbix + Grafana + Syslog-ng introduit la détection continue.

---

## Hypothèses de travail (à valider en Phase 11)

| ID | Hypothèse | Test de validation |
|----|-----------|-------------------|
| H1 | La segmentation VLAN + règles pfSense empêche la propagation latérale entre zones | Nmap VLAN40 → VLAN10 : doit être bloqué |
| H2 | Le chiffrement TLS 1.3 rend l'interception du trafic applicatif inutile | Capture Wireshark : contenu opaque sur port 443 |
| H3 | Les GPO permettent d'appliquer une politique de sécurité cohérente sur tous les postes | `gpresult /R` : toutes les GPO listées et appliquées |
| H4 | Le VPN avec authentification par certificat PKI est plus robuste qu'un accès direct | Tentative connexion sans cert valide : rejet TLS |
| H5 | La supervision centralisée permet de détecter une anomalie réseau en temps réel | Alerte Zabbix / Snort déclenchée sur scan Nmap |

---

## Concepts clés à maîtriser

### Sécurité réseau

| Concept | Définition | Lien avec le projet |
|---------|-----------|---------------------|
| VLAN 802.1Q | Réseau logique isolé, trunking par étiquetage | Segmentation des 5 zones |
| DMZ | Zone neutre entre réseau public et LAN | Apache/Tomcat DMZ 192.168.50.x |
| Deny by Default | Toute connexion non explicitement autorisée est bloquée | Politique pfSense globale |
| IDS/IPS Snort | Détection/prévention d'intrusion par signatures | Snort sur pfSense |
| ACL Cisco | Contrôle d'accès au niveau du switch L3 | Renfort du filtrage pfSense |
| VLAN MGMT | Plan de gestion réseau isolé du plan de données | VLAN 99 dédié SSH/admin |

### Cryptographie et PKI

| Concept | Définition | Lien avec le projet |
|---------|-----------|---------------------|
| TLS 1.3 | Protocole de chiffrement des communications | HTTPS Apache/Tomcat, tunnel VPN |
| PKI (Easy-RSA) | Infrastructure à clés publiques auto-gérée | CA TechCorp, certificats serveurs/clients |
| Certificat X.509 | Lie une clé publique à une identité vérifiée | Serveurs HTTPS, clients VPN |
| HSTS | Force le navigateur à toujours utiliser HTTPS | Actif sur Apache et Tomcat |
| Cipher suite | Combinaison d'algorithmes pour TLS | Durcissement : désactiver RC4, MD5, TLS < 1.2 |

### Gestion des identités (IAM)

| Concept | Définition | Lien avec le projet |
|---------|-----------|---------------------|
| Active Directory | Annuaire centralisé LDAP/Kerberos Microsoft | Authentification domaine `techcorp.local` |
| GPO | Politique appliquée automatiquement aux objets AD | Contrôle des postes utilisateurs |
| RBAC | Contrôle d'accès basé sur les rôles | Groupes AD + droits serveurs Linux |
| Kerberos | Protocole d'authentification réseau | Authentification AD interne |
| OU (Unité d'Organisation) | Conteneur logique AD pour appliquer les GPO | Admins / Employés / IT / Serveurs |

### Supervision et détection

| Concept | Définition | Lien avec le projet |
|---------|-----------|---------------------|
| SNMP | Protocole de supervision réseau standard | pfSense + Switch Cisco vers Zabbix |
| Syslog | Protocole de centralisation des journaux | pfSense + Linux → Syslog-ng |
| SIEM (basique) | Corrélation d'événements de sécurité | Zabbix + Grafana + logs Snort |
| Fail2ban | Détection et blocage des tentatives brute force | SSH + Apache sur serveurs Linux |

---

## Positionnement spécialité Sécurité & Gestion des Risques (N+1)

Ce stage est un **tremplin direct** vers la spécialité. Mapping des compétences :

| Compétence développée en stage | Module en Sécurité & Gestion des Risques |
|-------------------------------|------------------------------------------|
| Segmentation VLAN, DMZ, MGMT | Architecture de sécurité réseau |
| pfSense Deny by Default, Snort | Sécurité des systèmes et réseaux |
| PKI Easy-RSA, TLS 1.3, HSTS | Cryptographie appliquée |
| Active Directory, GPO, RBAC | Gestion des identités et des accès (IAM) |
| Zabbix, Syslog-ng, Grafana | Supervision et gestion des événements |
| Wireshark, Nmap, Fail2ban | Audit et analyse forensique |
| Matrice de flux, politique firewall | Politique de sécurité des SI (PSSI) |
| Hypothèses + tests de validation | Tests de pénétration et évaluation |
| Journal de bord, grille de tests | Gouvernance, Risque et Conformité (GRC) |

---

## Cadre de gestion des risques appliqué

L'architecture v2.0 applique concrètement les principes fondamentaux de la gestion des risques :

### Principe de défense en profondeur

```
Couche 1 : pfSense (Deny by Default + Snort)
Couche 2 : Cisco ACL (renfort L3)
Couche 3 : UFW + Fail2ban (pare-feu local serveurs)
Couche 4 : TLS 1.3 + HSTS (chiffrement applicatif)
Couche 5 : Active Directory + GPO (contrôle des accès)
Couche 6 : Zabbix + Syslog (détection et traçabilité)
```

### Principe du moindre privilège

- USERS ne peuvent pas accéder à MySQL (port 3306 bloqué)
- GUESTS sont totalement isolés du LAN
- VPN ne peut pas atteindre GUESTS ni MGMT
- Comptes de service Linux non-root, permissions minimales
- VLAN MGMT réservé aux seuls administrateurs IT

### Traçabilité et auditabilité

- Journalisation des règles pfSense (refus + autorisation)
- Syslog-ng centralisé sur 192.168.30.40
- Historique des connexions AD (journaux Windows Server)
- Alertes Snort (tentatives d'intrusion détectées)
- Grille de tests documentée (Phase 11)

---

## Référentiels et normes pertinents

### Normes de sécurité

| Norme | Pertinence |
|-------|-----------|
| **ISO/IEC 27001** | SMSI — cadre global de management de la sécurité |
| **ISO/IEC 27005** | Gestion des risques liés à la sécurité de l'information |
| **NIST SP 800-53** | Contrôles de sécurité pour les systèmes fédéraux (référence internationale) |
| **ANSSI — Guide sécurité réseaux** | Bonnes pratiques segmentation, DMZ, administration |
| **CIS Benchmarks** | Durcissement Linux, Windows Server, Cisco |

### Méthodes d'analyse de risques

| Méthode | Application |
|---------|------------|
| **EBIOS Risk Manager** (ANSSI) | Identifier les scénarios de menaces par zone réseau |
| **STRIDE** (Microsoft) | Classifier les menaces : Spoofing, Tampering, Repudiation, Information Disclosure, DoS, Elevation |

### Application STRIDE à l'architecture v2.0

| Menace STRIDE | Zone concernée | Contre-mesure mise en place |
|---------------|----------------|----------------------------|
| Spoofing (usurpation) | VLAN USERS | Authentification AD + Kerberos |
| Tampering (altération) | Transit réseau | TLS 1.3 + HSTS |
| Repudiation | Tous les serveurs | Syslog-ng centralisé |
| Information Disclosure | DMZ, HTTPS | TLS, séparation Apache DMZ/Interne |
| Denial of Service | pfSense | Snort IPS + règles firewall |
| Elevation of Privilege | GUESTS / VPN | Deny by Default, ACL VLAN40 |

---

## Questions de recherche pour le rapport de stage

Ces questions alimentent la partie théorique et démontrent la profondeur de la réflexion :

1. En quoi le modèle **Deny by Default** est-il supérieur au modèle **Permit by Default** dans un contexte d'entreprise ?
2. Comment l'approche **Zero Trust** remet-elle en question le périmètre traditionnel (VPN + firewall) mis en place ici, et quelle serait la prochaine étape d'évolution ?
3. Quelles sont les limites d'une **PKI interne auto-gérée** face à une PKI commerciale (Let's Encrypt, DigiCert) ?
4. Dans quelle mesure la supervision **Zabbix + Syslog** constitue-t-elle un SIEM basique, et que manque-t-il pour atteindre les standards d'un SIEM professionnel (Elastic SIEM, Splunk) ?
5. Comment les **GPO Windows** permettent-elles d'implémenter concrètement une PSSI conforme à ISO 27001 ?

---

## Synthèse : la valeur de ce projet pour le jury

Ce projet démontre simultanément :

- Une **démarche d'architecte sécurité** (analyse besoins → conception → déploiement → tests)
- Une **logique de défense en profondeur** (6 couches indépendantes)
- Une **capacité à relier les choix techniques à des politiques de sécurité** (GPO ↔ PSSI, TLS ↔ RGPD)
- Une **aptitude à superviser et détecter** (Zabbix, Syslog, Snort, Wireshark)
- Une **rigueur méthodologique** (hypothèses → tests → validation documentée)

Ce sont exactement les compétences attendues en **Sécurité & Gestion des Risques**.
