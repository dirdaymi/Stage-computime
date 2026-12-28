# 01 — Plan d'action
## Infrastructure Réseau d'Entreprise Virtualisée — v2.0
> Stage : Conception, déploiement et sécurisation sous GNS3 + pfSense + Cisco L3
> Établissement : Mundiapolis · Spécialité visée : Sécurité & Gestion des Risques

---

## Scénario d'entreprise

> **"TechCorp SA"** — PME de 80 employés, 4 départements (IT/Admin, Employés, Invités, Serveurs), souhaitant virtualiser son infrastructure, sécuriser les flux inter-zones, centraliser la gestion des identités et permettre l'accès distant sécurisé via VPN.

Ce scénario donne une logique métier à chaque choix d'architecture : les VLANs correspondent aux départements, les GPO aux politiques RH, le VPN aux collaborateurs nomades, et le VLAN 99 MGMT à l'équipe IT réseau.

---

## Architecture cible (v2.0)

```
             INTERNET (WAN simulé — 203.0.113.2/30)
                             |
                       [ pfSense ]
               Pare-feu · NAT · VPN · 802.1Q
               WAN / LAN Trunk / DMZ / VPN / MGMT
                       DENY BY DEFAULT
           /            |           |            \
          /             |           |             \
     DMZ           802.1Q        VPN            MGMT
192.168.50.1        Trunk      10.8.0.1      192.168.99.1
      |                |                          |
 ┌─────────────┐  [ Switch L3 Cisco ]        [ VLAN 99 ]
 │ Apache :443 │   VLANs + SVI + ACL         192.168.99.10
 │ 50.10       │         |
 │ Tomcat:8443 │    ─────┼─────────────
 │ 50.20       │    |    |      |     |
 └─────────────┘  V10   V20   V30   V40
                 ADMIN  USERS  SRV  GUESTS
                                |
                   AD/DNS · MySQL · Apache · Zabbix
```

---

## Plan d'adressage IP complet

| Zone / VLAN    | ID   | Réseau            | Passerelle   | Rôle                        |
|----------------|------|-------------------|--------------|-----------------------------|
| ADMIN          | 10   | 192.168.10.0/24   | .10.1        | Équipe IT — accès total     |
| USERS          | 20   | 192.168.20.0/24   | .20.1        | Employés — accès limité     |
| SERVERS        | 30   | 192.168.30.0/24   | .30.1        | Services internes critiques |
| GUESTS         | 40   | 192.168.40.0/24   | .40.1        | Invités — totalement isolés |
| DMZ            | —    | 192.168.50.0/24   | .50.1        | Services publics exposés    |
| MGMT ★NEW     | 99   | 192.168.99.0/24   | .99.1        | Administration réseau       |
| VPN            | —    | 10.8.0.0/24       | 10.8.0.1     | Clients distants OpenVPN    |
| WAN            | —    | 203.0.113.0/30    | 203.0.113.1  | Internet simulé (RFC 5737)  |

---

## Inventaire des hôtes

| Hôte              | IP             | OS / Service       | Port(s)    | Accès autorisé depuis       |
|-------------------|----------------|--------------------|------------|------------------------------|
| Apache DMZ        | 192.168.50.10  | Ubuntu / Apache2   | 80, 443    | Internet + USERS + VPN       |
| Tomcat DMZ        | 192.168.50.20  | Ubuntu / Tomcat    | 8080, 8443 | Internet + USERS + VPN       |
| AD / DNS          | 192.168.30.10  | Windows Server     | 53, 389    | ADMIN + USERS + SERVERS      |
| MySQL             | 192.168.30.20  | Ubuntu / MySQL     | 3306       | ADMIN + SERVERS uniquement   |
| Apache Interne    | 192.168.30.30  | Ubuntu / Apache2   | 443        | ADMIN + USERS + VPN          |
| Zabbix + Grafana  | 192.168.30.40  | Ubuntu / Zabbix    | 80, 3000   | ADMIN uniquement             |
| Admin Console     | 192.168.99.10  | Linux / SSH        | 22         | VLAN 99 MGMT uniquement      |

---

## Politique firewall — Deny by Default

| Source          | Destination     | Ports   | Action  | Justification                       |
|-----------------|-----------------|---------|---------|-------------------------------------|
| GUEST (V40)     | LAN / SERVERS   | Any     | DENY    | Isolation totale invités            |
| GUEST (V40)     | WAN Internet    | 80, 443 | ALLOW   | Navigation web uniquement           |
| DMZ             | LAN / VLAN30    | Any     | DENY    | Serveurs publics isolés du LAN      |
| ANY             | DMZ             | 80, 443 | ALLOW   | Accès public Apache/Tomcat          |
| USERS (V20)     | SERVERS (V30)   | 80, 443 | ALLOW   | Accès services internes             |
| USERS (V20)     | SERVERS (V30)   | 3306    | DENY    | MySQL non exposé aux users          |
| ADMIN (V10)     | ALL             | Any     | ALLOW   | Administration complète             |
| VPN (10.8.0.x)  | SERVERS (V30)   | 80, 443 | ALLOW   | Accès distant sécurisé              |
| VPN (10.8.0.x)  | GUEST (V40)     | Any     | DENY    | VPN ne peut pas atteindre GUESTS    |
| MGMT (V99)      | pfSense/Switch  | 22, 443 | ALLOW   | Admin réseau VLAN dédié             |
| SERVERS → DMZ   | Apache DMZ      | 443     | ALLOW   | Backend interne → front DMZ         |

---

## Phase 1 — Analyse et préparation (Semaine 1)

**Objectif :** Poser les bases conceptuelles avant toute manipulation technique.

- [ ] Rédiger le cahier des besoins (scénario TechCorp SA)
- [ ] Valider le schéma réseau v2.0 (draw.io ou diagrams.net)
- [ ] Finaliser le tableau d'adressage IP et la matrice de flux
- [ ] Identifier les risques techniques du projet (voir `04_suivi_evaluation.md`)
- [ ] Initialiser le journal de bord technique (voir `05_journal_de_bord.md`)
- [ ] Télécharger et préparer toutes les images : pfSense, Ubuntu 22.04, Windows Server 2022, Cisco IOSvL2
- [ ] Initialiser le dépôt Git du projet

**Livrable :** Cahier des besoins + schéma réseau validé

---

## Phase 2 — Environnement GNS3 (Semaine 2)

**Objectif :** Construire l'infrastructure de simulation complète et stable.

- [ ] Installer GNS3 client + GNS3 VM (VMware Workstation recommandé)
- [ ] Importer les images et vérifier le démarrage de chaque nœud
- [ ] Créer la topologie GNS3 selon l'architecture v2.0
- [ ] Câbler toutes les interfaces : WAN, LAN Trunk 802.1Q, DMZ, VLAN99 MGMT
- [ ] Sauvegarder la topologie GNS3 initiale (commit Git : "Phase 2 : topologie de base")

**Livrable :** Fichier `.gns3` fonctionnel + capture topologie

---

## Phase 3 — Segmentation réseau Cisco L3 (Semaines 3–4)

**Objectif :** Implémenter la segmentation VLAN avec routage L3 et ACL.

- [ ] Configurer les VLANs 10, 20, 30, 40, 99 (access + trunk 802.1Q)
- [ ] Créer les SVI pour chaque VLAN (interfaces virtuelles L3)
- [ ] Configurer les trunks 802.1Q vers pfSense (sub-interfaces)
- [ ] Implémenter les ACL Cisco en renfort firewall :
  - Bloquer VLAN40 → VLAN10/20/30 (isolation GUESTS)
  - Bloquer accès MySQL 3306 depuis VLAN20
  - Restreindre VLAN99 aux seuls équipements réseau
- [ ] Configurer DHCP par VLAN
- [ ] Tester connectivité et isolation inter-VLAN
- [ ] Exporter la configuration complète du switch

**Livrable :** Configs switch exportées + tableau d'adressage finalisé

---

## Phase 4 — Pare-feu pfSense — Deny by Default (Semaines 5–6)

**Objectif :** Appliquer une politique de sécurité périmétrique stricte.

- [ ] Installer pfSense CE, configurer les interfaces (WAN / DMZ / LAN Trunk / MGMT)
- [ ] Configurer les sub-interfaces VLAN 802.1Q sur l'interface LAN
- [ ] Implémenter toutes les règles du tableau firewall ci-dessus
- [ ] Configurer le NAT (outbound GUESTS + redirection de ports DMZ)
- [ ] Activer la journalisation des règles de refus
- [ ] Installer **Snort IDS/IPS** (paquets pfSense, règles Emerging Threats)
- [ ] Tester les blocages avec Wireshark et Nmap depuis VLAN40

**Livrable :** Backup pfSense (XML) + rapport de tests de filtrage

---

## Phase 5 — Active Directory, DNS et GPO (Semaines 7–8)

**Objectif :** Centraliser la gestion des identités et les politiques de sécurité.

- [ ] Installer Windows Server 2022 sur VLAN SERVERS (192.168.30.10)
- [ ] Promouvoir en contrôleur de domaine : `techcorp.local`
- [ ] Configurer le DNS Windows intégré à AD
- [ ] Créer la structure d'OU :
  ```
  techcorp.local
  ├── Admins    → PC Admin 1, PC Admin 2
  ├── Employes  → PC User 1, PC User 2
  ├── IT        → Comptes de service
  └── Serveurs  → Objets ordinateurs serveurs
  ```
- [ ] Définir et lier les GPO :
  - **GPO-Securite-Base** : mot de passe 10 car. min., complexité, expiration 90j
  - **GPO-Verrouillage** : session inactive 5 min
  - **GPO-Restrictions-Users** : blocage USB, restriction CMD/PowerShell
  - **GPO-Certificats** : déploiement CA TechCorp sur tous les postes
  - **GPO-Fond-Ecran** : fond d'écran entreprise (démonstration visuelle)
- [ ] Joindre les postes clients au domaine
- [ ] Valider avec `gpresult /R` et `rsop.msc`

**Livrable :** Export GPO + captures `gpresult` + rapport d'intégration AD

---

## Phase 6 — Services Linux par zone (Semaines 9–10)

**Objectif :** Déployer et durcir les services internes selon le principe de moindre exposition.

### Zone DMZ (192.168.50.x)

- [ ] **Apache DMZ** (50.10) : site web public, HTTPS, redirection HTTP → HTTPS
- [ ] **Tomcat DMZ** (50.20) : application Java publique, HTTPS port 8443

### Zone SERVERS (192.168.30.x)

- [ ] **Apache Interne** (30.30) : intranet TechCorp, HTTPS, accès ADMIN + USERS + VPN
- [ ] **MySQL** (30.20) : DB avec utilisateurs à privilèges minimaux, bind localhost
- [ ] **DNS** : intégré à Windows AD (30.10), résolution `techcorp.local`

### Durcissement commun (tous serveurs Linux)

- [ ] Désactiver login SSH root, clés SSH uniquement pour les admins
- [ ] Configurer UFW (pare-feu local adapté à chaque service)
- [ ] Installer Fail2ban (SSH + Apache)
- [ ] Créer des utilisateurs de service dédiés non-root

**Livrable :** Documentation services + tests d'accès par zone

---

## Phase 7 — PKI interne et HTTPS/TLS (Semaine 11)

**Objectif :** Chiffrer toutes les communications applicatives avec une PKI maîtrisée.

- [ ] Créer la PKI avec **Easy-RSA 3** :
  - CA racine : `TechCorp-CA`
  - Certificats serveurs : Apache DMZ, Apache Interne, Tomcat, OpenVPN
  - Certificats clients : comptes VPN
- [ ] Configurer TLS 1.2/1.3 uniquement (désactiver TLS 1.0, 1.1, SSL)
- [ ] Désactiver les ciphers faibles (RC4, MD5, DES, EXPORT)
- [ ] Activer HSTS sur Apache et Tomcat
- [ ] Déployer la CA `TechCorp-CA` via GPO sur tous les postes du domaine
- [ ] Vérifier avec `openssl s_client` et `testssl.sh`
- [ ] Capturer le handshake TLS avec Wireshark (ClientHello / Certificate)

**Livrable :** Certificats émis + rapport `testssl.sh` + captures TLS handshake

---

## Phase 8 — VPN OpenVPN (Semaine 12)

**Objectif :** Accès distant sécurisé avec contrôle d'accès par zone.

- [ ] Configurer OpenVPN Server sur pfSense (UDP 1194, PKI TechCorp-CA)
- [ ] Configurer split tunneling (seul le trafic `192.168.x.x` transite par VPN)
- [ ] Appliquer les règles pfSense sur interface tun0 :
  - VPN → SERVERS 80/443 : ALLOW
  - VPN → GUEST : DENY
  - VPN → MGMT : DENY
- [ ] Tester depuis un client simulé (VM externe ou VLAN40)
- [ ] Vérifier le chiffrement du tunnel (capture Wireshark UDP 1194)

**Scénario :** Collaborateur nomade (10.8.0.x) accède à l'intranet (30.30) et ne peut pas joindre VLAN GUESTS ni MGMT.

**Livrable :** Captures VPN + guide connexion client OpenVPN

---

## Phase 9 — Supervision : Zabbix + Grafana + Syslog (Semaine 13)

**Objectif :** Supervision centralisée — élément fortement différenciateur.

- [ ] Installer **Zabbix 6.4** + **Grafana** sur 192.168.30.40
- [ ] Activer SNMP sur pfSense et le switch Cisco
- [ ] Ajouter tous les équipements dans Zabbix (agents + SNMP)
- [ ] Configurer **Syslog-ng** : collecte centralisée des journaux pfSense + Linux
- [ ] Créer les dashboards Grafana : trafic VLAN, état services, alertes Snort
- [ ] Configurer une alerte Zabbix sur service DOWN

**Stack de supervision :**
```
pfSense ──SNMP──►
Switch  ──SNMP──►  [Zabbix 30.40] ──► [Grafana :3000]
Linux   ──Agent►
pfSense ──Syslog►  [Syslog-ng]  → /var/log/remote/
```

**Livrable :** Captures dashboards Grafana + configuration Syslog

---

## Phase 10 — Analyse réseau Wireshark (Semaine 14)

**Objectif :** Analyser et documenter la sécurité par des captures annotées.

| Scénario               | Protocoles          | Ce que l'on démontre              |
|------------------------|---------------------|-----------------------------------|
| Attribution DHCP       | DHCP 4 messages     | Adressage dynamique par VLAN      |
| Résolution DNS interne | DNS query/response  | Résolution `techcorp.local` via AD|
| HTTP vs HTTPS          | HTTP clair / TLS    | Chiffrement applicatif            |
| Handshake TLS          | ClientHello / Cert  | Négociation TLS 1.3               |
| Tunnel VPN             | UDP 1194 (opaque)   | Chiffrement canal VPN             |
| Blocage firewall       | ICMP V40 → V10      | Politique Deny by Default         |
| Auth AD                | Kerberos / LDAP     | Authentification centralisée      |
| Alerte Snort           | IDS alert log       | Détection d'anomalies réseau      |

**Livrable :** Fichiers `.pcap` annotés + rapport d'analyse Wireshark

---

## Phase 11 — Tests de sécurité et validation finale (Semaine 15)

**Objectif :** Valider l'infrastructure contre une grille de tests exhaustive.

### Tests fonctionnels

| Test                               | Résultat attendu         |
|------------------------------------|--------------------------|
| Ping VLAN10 → VLAN20               | OK                       |
| Ping VLAN40 → VLAN10               | BLOQUÉ par pfSense       |
| HTTPS Apache DMZ depuis USERS      | OK                       |
| HTTPS Apache Interne depuis VPN    | OK                       |
| VPN → VLAN GUESTS                  | BLOQUÉ                   |
| USERS → MySQL port 3306            | BLOQUÉ                   |
| GPO mot de passe appliquée         | OK (`gpresult`)          |
| Zabbix depuis VLAN ADMIN           | OK                       |
| Zabbix depuis VLAN USERS           | BLOQUÉ                   |
| SSH vers pfSense depuis MGMT (V99) | OK                       |

### Tests de sécurité

- [ ] Nmap depuis VLAN40 → blocage pfSense + alerte Snort
- [ ] Tentative HTTP → redirection HTTPS (HSTS actif)
- [ ] Connexion avec certificat invalide → rejet TLS
- [ ] Force brute SSH → déclenchement Fail2ban
- [ ] Vérification surface d'attaque par zone (ports ouverts)
- [ ] Accès MySQL depuis VLAN20 → doit être refusé

**Livrable :** Grille de tests complétée + rapport de validation final

---

## Améliorations avancées (si temps disponible)

| Amélioration                        | Valeur ajoutée                        | Difficulté |
|-------------------------------------|---------------------------------------|------------|
| MFA VPN (FreeRADIUS + TOTP)         | Authentification forte accès distant  | ★★★        |
| Reverse proxy Nginx devant DMZ      | Masquage infrastructure, WAF basique  | ★★         |
| Audit Lynis sur serveurs Linux      | Rapport de durcissement système       | ★          |
| Sauvegarde automatisée (scripts)    | Continuité et traçabilité             | ★          |
| Haute disponibilité pfSense (CARP)  | Résilience infrastructure             | ★★★        |
