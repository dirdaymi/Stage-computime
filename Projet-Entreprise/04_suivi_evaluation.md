# 04 — Suivi et évaluation du projet
## Infrastructure Réseau d'Entreprise Virtualisée — v2.0
> Stage : Conception, déploiement et sécurisation sous GNS3 + pfSense + Cisco L3
> Établissement : Mundiapolis · Spécialité visée : Sécurité & Gestion des Risques

---

## Tableau de bord global du projet

| Phase | Titre | Semaines | Statut | % Avancement |
|-------|-------|----------|--------|--------------|
| 1 | Analyse et préparation | S1 | ⬜ Non démarré | 0% |
| 2 | Environnement GNS3 | S2 | ⬜ Non démarré | 0% |
| 3 | Segmentation VLAN Cisco L3 | S3–S4 | ⬜ Non démarré | 0% |
| 4 | Pare-feu pfSense — Deny by Default | S5–S6 | ⬜ Non démarré | 0% |
| 5 | Active Directory, DNS, GPO | S7–S8 | ⬜ Non démarré | 0% |
| 6 | Services Linux par zone | S9–S10 | ⬜ Non démarré | 0% |
| 7 | PKI interne et HTTPS/TLS | S11 | ⬜ Non démarré | 0% |
| 8 | VPN OpenVPN | S12 | ⬜ Non démarré | 0% |
| 9 | Supervision Zabbix + Grafana | S13 | ⬜ Non démarré | 0% |
| 10 | Analyse réseau Wireshark | S14 | ⬜ Non démarré | 0% |
| 11 | Tests de sécurité + validation | S15 | ⬜ Non démarré | 0% |

**Légende :** ⬜ Non démarré · 🟡 En cours · ✅ Terminé · 🔴 Bloqué

---

## Grille d'évaluation des livrables

### Phase 1 — Analyse et préparation

| Livrable | Critère d'évaluation | Statut |
|----------|---------------------|--------|
| Cahier des besoins | Scénario TechCorp SA rédigé, besoins identifiés | ⬜ |
| Schéma réseau v2.0 | Toutes zones représentées (DMZ, VLANs, MGMT, VPN) | ⬜ |
| Tableau d'adressage IP | 8 zones, passerelles, rôles complétés | ⬜ |
| Matrice de flux | Source / destination / port / action pour toutes les zones | ⬜ |
| Dépôt Git initialisé | Structure de dossiers créée, premier commit | ⬜ |

### Phase 2 — GNS3

| Livrable | Critère d'évaluation | Statut |
|----------|---------------------|--------|
| Topologie GNS3 | Tous les nœuds câblés selon architecture v2.0 | ⬜ |
| Démarrage des VM | pfSense, Ubuntu, Windows Server, Cisco démarrent | ⬜ |
| Capture topologie | Screenshot de la topologie GNS3 complète | ⬜ |
| Sauvegarde Git | Commit "Phase 2 : topologie de base" | ⬜ |

### Phase 3 — VLANs et Cisco L3

| Livrable | Critère d'évaluation | Statut |
|----------|---------------------|--------|
| VLANs créés | VLAN 10, 20, 30, 40, 99 présents sur le switch | ⬜ |
| SVI configurées | Adresses IP correctes sur chaque SVI | ⬜ |
| Trunk 802.1Q | Trunk actif entre switch et pfSense | ⬜ |
| ACL Cisco | VLAN40 isolé, MySQL bloqué pour VLAN20 | ⬜ |
| Test connectivité | Ping inter-VLAN autorisés fonctionnels | ⬜ |
| Test isolation | Ping VLAN40 → VLAN10 : bloqué | ⬜ |
| Config exportée | `show run` sauvegardé dans `configs/cisco-switch.txt` | ⬜ |

### Phase 4 — pfSense

| Livrable | Critère d'évaluation | Statut |
|----------|---------------------|--------|
| Interfaces configurées | WAN / LAN Trunk / DMZ / MGMT / VPN | ⬜ |
| Sub-interfaces VLAN | VLAN 10, 20, 30, 40 sur interface LAN | ⬜ |
| Règles firewall | Toutes les règles du tableau "Deny by Default" saisies | ⬜ |
| NAT fonctionnel | GUESTS naviguent sur WAN 80/443 | ⬜ |
| Journalisation active | Les règles DENY journalisent | ⬜ |
| Snort installé | Snort actif avec règles Emerging Threats | ⬜ |
| Tests de blocage | Nmap depuis VLAN40 → alertes Snort déclenchées | ⬜ |
| Backup pfSense | Fichier XML sauvegardé dans `configs/` | ⬜ |

### Phase 5 — Active Directory

| Livrable | Critère d'évaluation | Statut |
|----------|---------------------|--------|
| Domaine créé | `techcorp.local` promu sur Windows Server | ⬜ |
| Structure OU | Admins / Employes / IT / Serveurs créées | ⬜ |
| Comptes utilisateurs | Au moins 4 comptes (2 admin, 2 users) | ⬜ |
| GPO-Securite-Base | Politique de mot de passe appliquée | ⬜ |
| GPO-Verrouillage | Session inactive 5 min active | ⬜ |
| GPO-Restrictions-Users | USB bloqué, CMD restreint sur VLAN USERS | ⬜ |
| GPO-Certificats | CA TechCorp déployée via GPO | ⬜ |
| Postes joints | PC Admin et PC User joints au domaine | ⬜ |
| Validation | `gpresult /R` confirme les GPO appliquées | ⬜ |

### Phase 6 — Services Linux

| Livrable | Critère d'évaluation | Statut |
|----------|---------------------|--------|
| Apache DMZ | Site accessible en HTTPS depuis USERS | ⬜ |
| Tomcat DMZ | Application Java accessible en HTTPS 8443 | ⬜ |
| Apache Interne | Intranet accessible ADMIN + USERS + VPN uniquement | ⬜ |
| MySQL | DB créée, utilisateurs dédiés, bind sécurisé | ⬜ |
| UFW actif | Pare-feu local configuré sur chaque serveur | ⬜ |
| Fail2ban actif | Protection SSH + Apache configurée | ⬜ |
| Utilisateurs service | Apache, Tomcat, MySQL tournent en non-root | ⬜ |

### Phase 7 — PKI et TLS

| Livrable | Critère d'évaluation | Statut |
|----------|---------------------|--------|
| CA TechCorp créée | `ca.crt` généré avec Easy-RSA | ⬜ |
| Certs serveurs | Apache DMZ, Apache Interne, Tomcat signés | ⬜ |
| Certs clients VPN | Au moins 2 certs clients VPN émis | ⬜ |
| HTTPS Apache | TLS 1.2/1.3 uniquement, HTTP redirigé | ⬜ |
| HTTPS Tomcat | Connector HTTPS 8443 actif | ⬜ |
| HSTS actif | Header HSTS présent (`curl -I`) | ⬜ |
| testssl.sh | Pas de vulnérabilités TLS critiques | ⬜ |
| Capture handshake | `.pcap` TLS ClientHello/Certificate sauvegardé | ⬜ |
| CA déployée GPO | CA présente dans le magasin de confiance des postes | ⬜ |

### Phase 8 — VPN OpenVPN

| Livrable | Critère d'évaluation | Statut |
|----------|---------------------|--------|
| Serveur OpenVPN | Actif sur pfSense UDP 1194 | ⬜ |
| Authentification PKI | Connexion uniquement avec cert valide TechCorp-CA | ⬜ |
| Accès SERVERS autorisé | Client VPN atteint Apache Interne (30.30) | ⬜ |
| Accès GUESTS bloqué | Client VPN ne peut pas joindre VLAN40 | ⬜ |
| Accès MGMT bloqué | Client VPN ne peut pas joindre VLAN99 | ⬜ |
| Tunnel chiffré | Wireshark UDP 1194 : contenu opaque | ⬜ |
| Guide connexion | Document `.md` expliquant la procédure client | ⬜ |

### Phase 9 — Supervision

| Livrable | Critère d'évaluation | Statut |
|----------|---------------------|--------|
| Zabbix installé | Interface web accessible sur 192.168.30.40:80 | ⬜ |
| Grafana installé | Dashboard accessible sur :3000 | ⬜ |
| SNMP pfSense | pfSense visible dans Zabbix (CPU, interfaces) | ⬜ |
| SNMP Cisco | Switch visible dans Zabbix | ⬜ |
| Agent Linux | Tous les serveurs Ubuntu supervisés | ⬜ |
| Agent Windows | Windows Server AD supervisé | ⬜ |
| Syslog-ng | Journaux pfSense + Linux centralisés | ⬜ |
| Dashboard Grafana | Trafic VLAN + état services visible | ⬜ |
| Alerte configurée | Alerte Zabbix sur service DOWN | ⬜ |
| Accès restreint | Zabbix inaccessible depuis VLAN USERS | ⬜ |

### Phase 10 — Wireshark

| Livrable | Critère d'évaluation | Statut |
|----------|---------------------|--------|
| DHCP.pcap | Capture 4 messages DHCP annotée | ⬜ |
| DNS.pcap | Résolution `techcorp.local` visible | ⬜ |
| HTTP-vs-HTTPS.pcap | Comparaison clair vs chiffré | ⬜ |
| TLS-handshake.pcap | ClientHello + Certificate visible | ⬜ |
| VPN-tunnel.pcap | UDP 1194 chiffré, contenu opaque | ⬜ |
| ICMP-blocage.pcap | VLAN40 → VLAN10 : ICMP bloqué | ⬜ |
| Kerberos.pcap | Authentification AD capturée | ⬜ |
| Rapport d'analyse | Document `.md` commentant chaque capture | ⬜ |

### Phase 11 — Tests de sécurité

| Test | Résultat attendu | Résultat obtenu | Statut |
|------|-----------------|-----------------|--------|
| Ping VLAN10 → VLAN20 | OK | | ⬜ |
| Ping VLAN40 → VLAN10 | BLOQUÉ | | ⬜ |
| HTTPS Apache DMZ (USERS) | OK | | ⬜ |
| HTTPS Apache Interne (VPN) | OK | | ⬜ |
| VPN → GUESTS | BLOQUÉ | | ⬜ |
| USERS → MySQL 3306 | BLOQUÉ | | ⬜ |
| GPO mdp appliquée | OK `gpresult` | | ⬜ |
| Nmap VLAN40 → alerte Snort | Alerte déclenchée | | ⬜ |
| Force brute SSH → Fail2ban | Ban actif | | ⬜ |
| HTTP → redirection HTTPS | 301 vers HTTPS | | ⬜ |
| Cert invalide → rejet TLS | Erreur TLS | | ⬜ |
| Zabbix depuis VLAN USERS | BLOQUÉ | | ⬜ |
| SSH pfSense depuis MGMT | OK | | ⬜ |

---

## Registre des risques techniques

| ID | Risque | Probabilité | Impact | Mitigation |
|----|--------|------------|--------|-----------|
| R01 | Images Cisco IOSvL2 introuvables | Moyenne | Élevé | Prévoir c7200 en alternative ; vérifier accès Cisco DevNet dès semaine 1 |
| R02 | RAM insuffisante pour toutes les VM | Élevée | Élevé | Démarrer les VM par phase ; ne pas tout lancer simultanément |
| R03 | Conflit IP entre VLANs | Faible | Moyen | Respecter strictement le plan d'adressage du fichier `01_plan_action.md` |
| R04 | pfSense ne route pas correctement les sub-interfaces | Moyenne | Élevé | Tester les sub-interfaces avec ping avant de configurer les règles |
| R05 | Certificats TechCorp-CA non reconnus par les navigateurs | Faible | Faible | Déployer la CA via GPO ; utiliser Firefox (configurable manuellement) |
| R06 | Snort en mode IPS bloque du trafic légitime | Moyenne | Moyen | Commencer en mode IDS (détection seule) puis passer en IPS progressivement |
| R07 | GNS3 VM instable ou trop lente | Moyenne | Élevé | Allouer suffisamment de RAM à la GNS3 VM (8 Go minimum recommandés) |
| R08 | Windows Server OOM dans GNS3 | Faible | Moyen | Allouer 4 Go RAM, désactiver les fonctionnalités inutiles |
| R09 | Perte de la configuration GNS3 | Faible | Très élevé | Commit Git après chaque phase ; export des configs équipements |
| R10 | Zabbix + Grafana trop gourmands pour la VM 30.40 | Moyenne | Moyen | Installer sur VM dédiée avec 2 Go RAM minimum |

---

## Indicateurs clés de réussite (KPI)

Ces indicateurs permettent d'évaluer objectivement la qualité du projet :

| KPI | Cible | Mesure |
|-----|-------|--------|
| Nombre de zones réseau isolées | 6 (ADMIN, USERS, SERVERS, GUESTS, DMZ, MGMT) | Vérification ping inter-zones |
| Règles firewall justifiées | 11 règles (tableau Deny by Default) | Export pfSense + tableau |
| Protocoles chiffrés | TLS 1.2/1.3 uniquement (0 fallback) | testssl.sh |
| GPO appliquées | 5 GPO minimum | `gpresult /R` sur 2 postes |
| Services supervisés | 6 (pfSense, Switch, 3 Linux, Windows AD) | Dashboard Zabbix |
| Captures Wireshark annotées | 7 scénarios documentés | Dossier `captures/` |
| Tests de sécurité réussis | 13/13 résultats conformes | Grille Phase 11 |
| Commits Git | 1 par phase minimum (11 commits) | `git log` |

---

## Planning Gantt simplifié

```
Semaine →   S1   S2   S3   S4   S5   S6   S7   S8   S9   S10  S11  S12  S13  S14  S15
Phase 1   [ ## ]
Phase 2        [ ## ]
Phase 3             [ ## ][ ## ]
Phase 4                        [ ## ][ ## ]
Phase 5                                    [ ## ][ ## ]
Phase 6                                                 [ ## ][ ## ]
Phase 7                                                             [ ## ]
Phase 8                                                                   [ ## ]
Phase 9                                                                        [ ## ]
Phase 10                                                                             [ ## ]
Phase 11                                                                                  [ ## ]
Rapport   [                   Rédaction continue tout au long du stage                   ]
```

---

## Suivi hebdomadaire (template)

Copier ce bloc dans le journal de bord chaque semaine :

```markdown
## Semaine [N] — du [date] au [date]

### Objectifs de la semaine
- [ ] ...
- [ ] ...

### Réalisations
- ...

### Difficultés rencontrées
- Problème : ...
- Solution appliquée : ...

### Décisions techniques prises
- ...

### Livrables produits
- [ ] Fichier / Config / Capture : ...

### Objectifs semaine suivante
- [ ] ...
```

---

## Critères d'évaluation du rapport de stage

| Critère | Poids | Points d'attention |
|---------|-------|-------------------|
| Qualité de l'architecture (justification des choix) | 25% | Expliquer pourquoi chaque décision, pas seulement comment |
| Démonstration de la sécurité (Wireshark, tests) | 25% | Preuves visuelles avant/après, captures annotées |
| Maîtrise technique (profondeur des configurations) | 20% | Montrer les commandes, configs, pas seulement les résultats |
| Lien avec la gestion des risques (STRIDE, ISO 27001) | 15% | Relier chaque choix à un référentiel ou une menace |
| Qualité rédactionnelle et documentation | 15% | Journal de bord tenu, grille de tests complète, Git actif |
