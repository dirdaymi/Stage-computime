# 03 — Outils nécessaires
## Infrastructure Réseau d'Entreprise Virtualisée — v2.0
> Ce fichier recense tous les outils, logiciels, images et ressources nécessaires, organisés par catégorie.

---

## Prérequis matériels (machine hôte)

| Ressource | Minimum | Recommandé |
|-----------|---------|------------|
| RAM | 16 Go | 32 Go |
| CPU | 4 cœurs (VT-x activé) | 8 cœurs |
| Stockage | 150 Go libres (SSD) | 250 Go SSD |
| OS hôte | Windows 10/11 | Ubuntu 22.04 LTS |

> **Obligatoire :** Activer la virtualisation matérielle dans le BIOS (Intel VT-x / AMD-V).

---

## 1 — Simulation réseau (GNS3)

| Élément | Version | Lien |
|---------|---------|------|
| GNS3 client | 2.2.x | https://www.gns3.com/software/download |
| GNS3 VM | Même version que le client | https://github.com/GNS3/gns3-gui/releases |
| VMware Workstation Player | Dernière version | https://www.vmware.com/products/workstation-player |

### Images Cisco

| Image | Usage | Format |
|-------|-------|--------|
| Cisco IOSvL2 | Switch L2/L3 VLANs + SVI + ACL | `.vmdk` (Cisco DevNet) |
| Cisco c7200 | Routeur alternatif | `.bin` |

> Images légales via Cisco Networking Academy ou Cisco DevNet Sandbox (compte gratuit).

---

## 2 — Pare-feu et sécurité périmétrique

### pfSense CE

| Élément | Détail |
|---------|--------|
| Version | pfSense CE 2.7.x |
| Téléchargement | https://www.pfsense.org/download/ |
| RAM allouée | 1 Go minimum |
| Interfaces à configurer | WAN · LAN Trunk 802.1Q · DMZ · MGMT (VLAN99) |

### Paquets pfSense à installer

| Paquet | Rôle |
|--------|------|
| **Snort** | IDS/IPS — règles Emerging Threats (clé Oinkcode gratuite) |
| **openvpn-client-export** | Export automatique config client VPN |
| **pfBlockerNG** (optionnel) | Blocage IP/domaines malveillants |

> Clé Oinkcode Snort (gratuite) : https://www.snort.org/users/sign_up

---

## 3 — Infrastructure Windows

### Windows Server 2022

| Élément | Détail |
|---------|--------|
| Édition | Évaluation 180 jours (ISO officielle) |
| Téléchargement | https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2022 |
| RAM allouée | 4 Go recommandés |
| IP | 192.168.30.10 (VLAN SERVERS) |
| Rôles | AD DS · DNS intégré · DHCP (optionnel) · CA (si PKI Windows) |

### Windows 10/11 Client (tests GPO)

| Élément | Détail |
|---------|--------|
| Usage | Postes clients du domaine `techcorp.local` |
| Source | ISO évaluation ou VHD : https://developer.microsoft.com/en-us/windows/downloads/virtual-machines/ |

### Outils d'administration AD

| Outil | Usage | Commande / Accès |
|-------|-------|-----------------|
| RSAT | Administration AD depuis poste client | Fonctionnalités Windows optionnelles |
| `gpresult /R` | Vérifier les GPO appliquées | CMD en tant qu'admin |
| `gpupdate /force` | Forcer la mise à jour des GPO | CMD |
| ADUC | Gestion OUs et comptes | `dsa.msc` |
| GPMC | Édition et liaison des GPO | `gpmc.msc` |
| RSOP | Résultante de stratégie de groupe | `rsop.msc` |

---

## 4 — Services Linux (Ubuntu Server 22.04)

| Élément | Détail |
|---------|--------|
| OS | Ubuntu Server 22.04 LTS |
| Téléchargement | https://ubuntu.com/download/server |
| RAM par VM | 512 Mo à 1 Go |
| Nombre de VM | 4 (Apache DMZ · Tomcat DMZ · MySQL/Apache Interne · Zabbix) |

### Services à installer par hôte

| Hôte | IP | Paquets | Ports |
|------|-----|---------|-------|
| Apache DMZ | 192.168.50.10 | `apache2`, `ufw`, `fail2ban` | 80, 443 |
| Tomcat DMZ | 192.168.50.20 | `tomcat10`, `ufw` | 8080, 8443 |
| MySQL + Apache Interne | 192.168.30.20/.30 | `mysql-server`, `apache2`, `ufw`, `fail2ban` | 3306, 443 |
| Zabbix + Grafana | 192.168.30.40 | `zabbix-server`, `grafana`, `syslog-ng` | 80, 3000 |

---

## 5 — Supervision (Zabbix + Grafana + Syslog-ng) ★NEW

### Zabbix 6.4

| Élément | Détail |
|---------|--------|
| Version | Zabbix 6.4 LTS |
| Téléchargement | https://www.zabbix.com/download |
| IP | 192.168.30.40 (VLAN SERVERS) |
| Accès | VLAN ADMIN uniquement (port 80) |

### Installation rapide Zabbix (Ubuntu 22.04)

```bash
wget https://repo.zabbix.com/zabbix/6.4/ubuntu/pool/main/z/zabbix-release/zabbix-release_6.4-1+ubuntu22.04_all.deb
dpkg -i zabbix-release_6.4-1+ubuntu22.04_all.deb
apt update
apt install zabbix-server-mysql zabbix-frontend-php zabbix-apache-conf zabbix-sql-scripts zabbix-agent
```

### Grafana

| Élément | Détail |
|---------|--------|
| Version | Grafana OSS dernière version |
| Téléchargement | https://grafana.com/grafana/download |
| Port | 3000 |
| Plugin requis | alexanderzobnin-zabbix-app (source de données Zabbix) |

### Syslog-ng

```bash
apt install syslog-ng
# Configuration : /etc/syslog-ng/syslog-ng.conf
# Réception UDP 514 depuis pfSense et serveurs Linux
# Stockage : /var/log/remote/<hostname>/
```

### Configuration SNMP sur pfSense

```
System → Advanced → SNMP
Community : techcorp_snmp_ro
IP autorisée : 192.168.30.40 (Zabbix uniquement)
```

### Configuration SNMP sur Cisco (IOS)

```
snmp-server community techcorp_snmp_ro RO
snmp-server host 192.168.30.40 techcorp_snmp_ro
```

---

## 6 — PKI et chiffrement TLS

### Easy-RSA 3 (recommandé)

| Élément | Détail |
|---------|--------|
| Version | Easy-RSA 3.x |
| Inclus dans | OpenVPN / disponible standalone |
| Documentation | https://easy-rsa.readthedocs.io |

### Commandes PKI Easy-RSA

```bash
# Initialiser la PKI
./easyrsa init-pki

# Créer la CA racine TechCorp
./easyrsa build-ca nopass

# Émettre un certificat serveur
./easyrsa gen-req apache-dmz nopass
./easyrsa sign-req server apache-dmz

# Émettre un certificat client VPN
./easyrsa gen-req vpn-client01 nopass
./easyrsa sign-req client vpn-client01
```

### Vérification TLS

| Outil | Usage | Commande |
|-------|-------|---------|
| `openssl s_client` | Vérifier cert + version TLS | `openssl s_client -connect 192.168.50.10:443` |
| `testssl.sh` | Audit complet TLS CLI | `./testssl.sh https://192.168.50.10` |
| `nmap ssl-enum-ciphers` | Lister ciphers acceptés | `nmap -p 443 --script ssl-enum-ciphers <ip>` |

### Durcissement TLS Apache (exemple `/etc/apache2/sites-available/default-ssl.conf`)

```apache
SSLEngine on
SSLProtocol -all +TLSv1.2 +TLSv1.3
SSLCipherSuite ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384
SSLHonorCipherOrder on
Header always set Strict-Transport-Security "max-age=31536000; includeSubDomains"
```

---

## 7 — VPN OpenVPN

| Élément | Détail |
|---------|--------|
| Serveur | Intégré dans pfSense CE |
| Client | OpenVPN client 2.6.x |
| Téléchargement client | https://openvpn.net/community-downloads/ |
| Port | UDP 1194 |
| Authentification | Certificats PKI TechCorp-CA |

### Configuration split tunneling (client `.ovpn`)

```
# Seul le trafic 192.168.x.x passe par le VPN
route 192.168.10.0 255.255.255.0
route 192.168.20.0 255.255.255.0
route 192.168.30.0 255.255.255.0
route 192.168.50.0 255.255.255.0
# Exclure explicitement GUESTS et MGMT
```

---

## 8 — Analyse réseau et sécurité

### Wireshark

| Élément | Détail |
|---------|--------|
| Version | 4.x |
| Téléchargement | https://www.wireshark.org/download.html |

### Filtres Wireshark essentiels pour ce projet

| Protocole / Scénario | Filtre |
|----------------------|--------|
| DHCP | `bootp` |
| DNS | `dns` |
| HTTP (clair) | `http` |
| HTTPS / TLS | `tls` |
| Handshake TLS | `tls.handshake` |
| Certificat TLS | `tls.handshake.type == 11` |
| VPN OpenVPN UDP | `udp.port == 1194` |
| ICMP (test blocage) | `icmp` |
| LDAP Active Directory | `ldap` |
| Kerberos | `kerberos` |
| SNMP (supervision) | `snmp` |
| Syslog | `syslog` |
| Par source VLAN | `ip.src == 192.168.40.0/24` |

### Nmap (tests de sécurité)

| Objectif | Commande |
|----------|---------|
| Scan depuis VLAN GUESTS (test isolation) | `nmap -sV 192.168.10.0/24` |
| Audit TLS serveur DMZ | `nmap -p 443 --script ssl-enum-ciphers 192.168.50.10` |
| Détection OS et services | `nmap -A 192.168.30.0/24` |
| Vérifier ports ouverts pfSense | `nmap -p 22,80,443,1194 <ip_pfsense>` |
| Scan UDP | `nmap -sU -p 161,1194 <ip>` |

### Autres outils de test

| Outil | Usage |
|-------|-------|
| `curl -v https://...` | Vérifier HTTPS et certificat depuis CLI |
| `dig @192.168.30.10 techcorp.local` | Tester la résolution DNS AD |
| `ssh -v admin@192.168.99.10` | Vérifier SSH VLAN MGMT |
| **Lynis** | Audit de durcissement système Linux — https://cisofy.com/lynis/ |
| **Fail2ban-client status** | Vérifier les bans actifs |

---

## 9 — Documentation et gestion de projet

### Prise de notes et journal de bord

| Outil | Usage | Lien |
|-------|-------|------|
| **Obsidian** (recommandé) | Journal Markdown lié, backlinks, graphe | https://obsidian.md |
| VS Code + extension Markdown | Édition `.md` avec aperçu | https://code.visualstudio.com |
| Notion | Alternative cloud | https://notion.so |

### Schémas réseau

| Outil | Usage | Lien |
|-------|-------|------|
| **Draw.io / diagrams.net** | Schémas réseau professionnels (gratuit) | https://app.diagrams.net |
| Cisco Packet Tracer | Schémas visuels Cisco | https://www.netacad.com |

### Versionnement des configurations

```bash
# Initialisation
git init stage-techcorp
cd stage-techcorp
mkdir configs/ captures/ scripts/ docs/

# Structure recommandée
stage-techcorp/
├── configs/
│   ├── cisco-switch.txt
│   ├── pfsense-backup.xml
│   └── apache-ssl.conf
├── captures/
│   ├── tls-handshake.pcap
│   └── vpn-tunnel.pcap
├── scripts/
│   └── easyrsa-commands.sh
└── docs/
    ├── 01_plan_action.md
    ├── 02_problematique_cadrage.md
    ├── 03_outils_necessaires.md
    ├── 04_suivi_evaluation.md
    └── 05_journal_de_bord.md

# Commit régulier (après chaque phase)
git add .
git commit -m "Phase 4 : pfSense règles firewall validées"
git push origin main
```

---

## Récapitulatif des téléchargements — ordre de priorité

| Priorité | Outil | Taille estimée |
|----------|-------|---------------|
| 1 | GNS3 client + GNS3 VM (même version) | ~2 Go |
| 2 | VMware Workstation Player | ~600 Mo |
| 3 | pfSense CE ISO | ~800 Mo |
| 4 | Ubuntu Server 22.04 LTS ISO | ~1.4 Go |
| 5 | Windows Server 2022 ISO (évaluation) | ~5 Go |
| 6 | Images Cisco IOSvL2 (via Cisco DevNet) | ~200 Mo |
| 7 | Wireshark 4.x | ~80 Mo |
| 8 | OpenVPN client | ~10 Mo |
| 9 | Easy-RSA 3 | ~1 Mo |
| 10 | Nmap + testssl.sh | ~30 Mo |
| 11 | Obsidian ou VS Code | ~150 Mo |
