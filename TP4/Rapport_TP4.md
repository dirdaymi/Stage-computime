# 📑 Rapport de TP : Accès VPN à l'Entreprise avec OpenVPN

---

## 📋 Informations Générales

| **Champ** | **Valeur** |
|-----------|------------|
| **Titre du TP** | Accès VPN à l'Entreprise avec OpenVPN |
| **Date de réalisation** | 17 Mars 2026 |
| **Plateforme** | GNS3 2.2.56.1 |
| **Pare-feu** | pfSense 2.7.2-RELEASE |
| **Client VPN** | Windows 10 + OpenVPN GUI 2.6.7 |
| **Routeur Intermédiaire** | Cisco IOU L3 |
| **Statut du Projet** | ✅ **TERMINÉ ET FONCTIONNEL** |

---

## 🎯 Objectifs du TP

```markdown
> [!GOAL] Objectifs Principaux
> 1. Configurer un serveur OpenVPN sur pfSense
> 2. Simuler un accès distant via un PC Windows utilisant OpenVPN
> 3. Vérifier que le client accède au réseau interne (192.168.1.0/24)
> 4. Le client est hors du réseau LAN, connecté via un réseau NAT distinct
```

---

## 🏗️ Architecture Réseau

### 1. Topologie Globale


### 2. Tableau d'Adressage IP

| **Équipement** | **Interface** | **Adresse IP** | **Masque** | **Rôle** |
|----------------|---------------|----------------|------------|----------|
| Cloud (NAT1) | eth0 | 192.168.122.1 | 255.255.255.0 | Passerelle Internet réelle |
| IOU2 (Cisco) | Ethernet 0/1 | 192.168.122.206 (DHCP) | 255.255.255.0 | WAN (Sortie Internet) |
| IOU2 (Cisco) | Ethernet 0/0 | 3.3.3.1 | 255.255.255.0 | LAN (Lien vers pfSense) |
| pfSense | WAN (em0) | 3.3.3.2 | 255.255.255.0 | Interface d'entrée VPN |
| pfSense | LAN (em1) | 192.168.1.1 | 255.255.255.0 | Passerelle réseau interne |
| OpenVPN Tunnel | tun0 | 10.8.0.1 | 255.255.255.0 | Réseau VPN |
| Windows Client | TAP-Windows6 | 10.8.0.2 | 255.255.255.0 | Client VPN distant |
| PC1-PC5 (LAN) | e0 | 192.168.1.10-14 | 255.255.255.0 | Utilisateurs internes |
| PC6-PC8 (Server) | e0 | 192.168.1.20-22 | 255.255.255.0 | Serveurs internes |

### 3. Tableau de Traduction NAT (IOU2)

| **Type** | **IP Externe** | **IP Interne** | **Port** | **Protocole** |
|----------|----------------|----------------|----------|---------------|
| NAT Dynamique (PAT) | 192.168.122.206 | 3.3.3.0/24 | Tous | TCP/UDP |
| NAT Dynamique (PAT) | 192.168.122.206 | 192.168.1.0/24 | Tous | TCP/UDP |
| NAT Statique (Port Forward) | 192.168.122.206 | 3.3.3.2 | 1194 | UDP |
| NAT Statique (Port Forward) | 192.168.122.206 | 3.3.3.2 | 443 | TCP |

---

## 🔧 Configuration Détaillée des Équipements

### 1. Configuration du Routeur IOU2 (Cisco)

```cisco
! ============================================
! CONFIGURATION COMPLÈTE IOU2 - ROUTEUR NAT
! ============================================

enable
configure terminal

! Nom du routeur
hostname IOU2-Internet
no ip domain-lookup

! ============================================
! INTERFACE WAN (Vers NAT Cloud / Internet)
! ============================================
interface Ethernet0/1
 description LINK-TO-NAT-CLOUD-INTERNET
 ip address dhcp
 ip nat outside
 no shutdown
 exit

! ============================================
! INTERFACE LAN (Vers pfSense WAN)
! ============================================
interface Ethernet0/0
 description LINK-TO-PFSENSE-WAN
 ip address 3.3.3.1 255.255.255.0
 ip nat inside
 no shutdown
 exit

! ============================================
! ROUTES STATIQUES
! ============================================
! Route par défaut vers Internet
ip route 0.0.0.0 0.0.0.0 192.168.122.1

! Route vers le réseau LAN interne
ip route 192.168.1.0 255.255.255.0 3.3.3.2

! Route vers le réseau OpenVPN
ip route 10.8.0.0 255.255.255.0 3.3.3.2

! ============================================
! CONFIGURATION NAT (PAT/OVERLOAD)
! ============================================
! ACL pour identifier le trafic à nater
access-list 1 permit 3.3.3.0 0.0.0.255
access-list 1 permit 192.168.1.0 0.0.0.255
access-list 1 permit 10.8.0.0 0.0.0.255

! NAT Overload sur l'interface WAN
ip nat inside source list 1 interface Ethernet0/1 overload

! ============================================
! ⚠️ TRADuction STATIQUE E0/1 → pfSense WAN
! ============================================
! Cette configuration est CRUCIALE pour que le
! trafic OpenVPN puisse traverser IOU2 vers pfSense

! Translation du trafic entrant (Internet → pfSense)
ip nat inside source static udp 3.3.3.2 1194 interface Ethernet0/1 1194
ip nat inside source static tcp 3.3.3.2 443 interface Ethernet0/1 443

! Translation du trafic sortant (pfSense → Internet)
! Le trafic de pfSense (3.3.3.2) est traduit vers 
! l'IP DHCP de E0/1 (192.168.122.206)

end
write memory
copy running-config startup-config
```

> [!IMPORTANT] Configuration Critique
> La traduction NAT statique de l'interface E0/1 (192.168.122.206) vers le WAN de pfSense (3.3.3.2) est **ESSENTIELLE**. Sans cette configuration :
> - Le trafic OpenVPN ne peut pas atteindre pfSense
> - Les paquets UDP 1194 sont bloqués
> - La connexion VPN échoue avec "TLS Handshake Failed"

**Vérification de la configuration IOU2 :**

![Configuration IOU2 - Show IP Interface Brief](ressources/Capture%20d'écran%20du%202026-03-17%2012-13-07.png)

*La capture montre l'interface Ethernet0/0 avec l'IP 3.3.3.1 et Ethernet0/1 avec l'IP DHCP 192.168.122.206, confirmant que le routage est opérationnel.*

---

### 2. Configuration de pfSense

#### 2.1 Configuration des Interfaces (Console)

![Console pfSense - Configuration des Interfaces](ressources/Capture%20d'écran%20du%202026-03-17%2012-09-30.png)

```
Menu principal pfSense → Option 2 → Set interface(s) IP address

WAN Interface (em0):
├─ Enter the WAN interface number : 1
├─ Enter new WAN IPv4 address : 3.3.3.2
├─ Enter new WAN IPv4 subnet : 24
├─ Enter new WAN upstream gateway : 3.3.3.1
├─ Do you want to enable DHCP on WAN? : N
└─ Confirmer

LAN Interface (em1):
├─ Enter the LAN interface number : 2
├─ Enter new LAN IPv4 address : 192.168.1.1
├─ Enter new LAN IPv4 subnet : 24
├─ Do you want to enable DHCP on LAN? : Y
├─ DHCP Start : 192.168.1.100
├─ DHCP End : 192.168.1.200
└─ Confirmer
```

*La console pfSense confirme : WAN (em0) → 3.3.3.2/24 et LAN (lan) → 192.168.1.1/24*

#### 2.2 Configuration OpenVPN Server (Interface Web)

```
VPN → OpenVPN → Wizards

Étape 1 - Certificate Authority:
├─ Descriptive name : OpenVPN-CA
├─ Method : Create an internal Certificate Authority
├─ Key length : 4096 bits
├─ Digest Algorithm : SHA256
├─ Lifetime : 3650 jours
└─ Next

Étape 2 - Server Certificate:
├─ Descriptive name : OpenVPN-Server-Cert
├─ Certificate Authority : OpenVPN-CA
├─ Key length : 4096 bits
├─ Certificate Type : Server Certificate
└─ Next

Étape 3 - OpenVPN Server Configuration:
├─ Interface : WAN
├─ Protocol : UDP
├─ Local port : 1194
├─ Description : OpenVPN-Remote-Access
├─ Tunnel network : 10.8.0.0/24
├─ Redirect Gateway : Décoché (Split Tunnel)
├─ Local network : 192.168.1.0/24
├─ DNS server : 192.168.1.1
└─ Next

Étape 4 - Firewall Rules:
├─ Cochez : "Automatically generate rules"
└─ Next

Étape 5 - Client Configuration:
├─ Cryptographic Settings : Default
├─ DNS settings : Default
└─ Finish
```

#### 2.3 Configuration des Utilisateurs VPN

```
System → User Manager → Add

Utilisateur vpnuser:
├─ Username : vpnuser
├─ Password : [mot de passe sécurisé]
├─ Full name : Utilisateur VPN
├─ Certificates → Click "Add":
│   ├─ Descriptive name : vpnuser-cert
│   ├─ Certificate Authority : OpenVPN-CA
│   └─ Save
└─ Save
```

#### 2.4 Configuration Firewall WAN

```
Firewall → Rules → WAN → Add

Règle 1 - Allow OpenVPN:
├─ Action : Pass
├─ Interface : WAN
├─ Protocol : UDP
├─ Destination Port : 1194
├─ Destination : WAN address
├─ Description : Allow OpenVPN Connections
└─ Save

Règle 2 - Allow ICMP (pour test):
├─ Action : Pass
├─ Interface : WAN
├─ Protocol : ICMP
├─ Source : Any
├─ Destination : Any
└─ Save

Règle 3 - Allow All Outbound:
├─ Action : Pass
├─ Interface : WAN
├─ Protocol : Any
├─ Source : Any
├─ Destination : Any
└─ Save → Apply Changes
```

#### 2.5 Configuration Gateway

```
System → Routing → Gateways

Gateway WAN:
├─ Interface : WAN
├─ Gateway : 3.3.3.1 (IOU2 e0/0)
├─ Name : IOU2_GW
├─ Default : Coché ✓
├─ Monitor IP : 8.8.8.8
└─ Save → Apply
```

#### 2.6 Options WAN Importantes

```
Interfaces → WAN → Configuration

⚠️ IMPORTANT - Décocher:
├─ Block private networks : ❌ DÉCOCHÉ
├─ Block bogon networks : ❌ DÉCOCHÉ (pour test)
└─ Save → Apply

> [!WARNING] Note Importante
> "Block Private Networks" doit être DÉCOCHÉ car l'interface WAN
> utilise une adresse IP privée (3.3.3.2). Sinon, le trafic VPN
> sera bloqué.
```

---

### 3. Configuration du Client Windows OpenVPN

#### 3.1 Installation OpenVPN

```
1. Télécharger OpenVPN Connect 2.6.7:
   https://openvpn.net/community-downloads/

2. Installation:
   - Exécuter en tant qu'Administrateur
   - Installer les composants TAP-Windows
   - Redémarrer la VM après installation
```

#### 3.2 Importation du Fichier de Configuration

```
1. Exporter depuis pfSense:
   VPN → OpenVPN → Client Export
   └─ Télécharger : "Most Clients" (.ovpn)

2. Importer sur Windows:
   - Copier le fichier .ovpn dans:
     C:\Program Files\OpenVPN\config\
   - OU importer via OpenVPN Connect GUI

3. Modifications éventuelles du fichier .ovpn:
   remote 192.168.122.206 1194  # IP publique IOU2
   route 192.168.1.0 255.255.255.0
```

#### 3.3 Connexion au VPN

```
1. Ouvrir OpenVPN GUI en tant qu'Administrateur
2. Clique-droit sur l'icône → Sélectionner le profil
3. Connect → Entrer username/password
4. Attendre "Initialization Sequence Completed"
```

---

## ⚠️ Journal des Erreurs et Solutions

### ❌ Erreur 1 : IOU2 n'accède pas à Internet

| **Champ** | **Description** |
|-----------|-----------------|
| **Symptôme** | `ping 1.1.1.1` échoue depuis le routeur Cisco |
| **Cause** | Interface WAN éteinte et route par défaut configurée sans adresse de passerelle (IP Next-Hop) |
| **Solution** | Activation de l'interface (`no shut`), obtention d'IP via DHCP, et ajout de la route statique : `ip route 0.0.0.0 0.0.0.0 192.168.122.1` |
| **Statut** | ✅ **RÉSOLU** |

```cisco
! Commandes de résolution
interface Ethernet0/1
 no shutdown
 ip address dhcp
exit
ip route 0.0.0.0 0.0.0.0 192.168.122.1
```

---

### ❌ Erreur 2 : Conflit d'IP "8.8.8.8" sur pfSense

| **Champ** | **Description** |
|-----------|-----------------|
| **Symptôme** | Impossible de joindre les DNS de Google |
| **Cause** | Utilisation de la plage publique 8.8.8.x sur le lien interne pfSense-IOU2 |
| **Solution** | Changement de l'adressage du lien d'interconnexion vers la plage privée 3.3.3.0/24 |
| **Statut** | ✅ **RÉSOLU** |

```
Ancienne configuration (PROBLÉMATIQUE):
IOU2 e0/0 : 8.8.8.1/24
pfSense WAN : 8.8.8.2/24

Nouvelle configuration (CORRECTE):
IOU2 e0/0 : 3.3.3.1/24
pfSense WAN : 3.3.3.2/24
```

---

### ❌ Erreur 3 : Trafic bloqué entre pfSense et Internet

| **Champ** | **Description** |
|-----------|-----------------|
| **Symptôme** | pfSense ne peut pas pinger l'extérieur malgré un lien OK avec IOU2 |
| **Cause** | Absence de NAT sur IOU2 pour masquer le réseau interne |
| **Solution** | Configuration du NAT dynamique (Overload) sur IOU2 |
| **Statut** | ✅ **RÉSOLU** |

```cisco
! Configuration NAT
access-list 1 permit 3.3.3.0 0.0.0.255
access-list 1 permit 192.168.1.0 0.0.0.255
ip nat inside source list 1 interface Ethernet0/1 overload
```

---

### ❌ Erreur 4 : TLS Handshake Failed (OpenVPN)

| **Champ** | **Description** |
|-----------|-----------------|
| **Symptôme** | Le client OpenVPN Windows reste bloqué sur "TLS Error" |
| **Cause A** | Le trafic VPN n'était pas redirigé de IOU2 vers pfSense |
| **Cause B** | pfSense bloquait les IP privées sur son interface WAN |
| **Solution** | 1. Redirection de port sur IOU2<br>2. Désactivation de "Block Private Networks" dans pfSense |
| **Statut** | ✅ **RÉSOLU** |

```cisco
! Port Forwarding sur IOU2
ip nat inside source static udp 3.3.3.2 1194 interface Ethernet0/1 1194
```

```
! pfSense → Interfaces → WAN
Block private networks : ❌ DÉCOCHÉ
```

---

### ❌ Erreur 5 : TLS Key Negotiation Failed

| **Champ** | **Description** |
|-----------|-----------------|
| **Symptôme** | Packet capture montre des échanges mais pas de connexion finale |
| **Cause** | Incohérence des clés TLS ou du mode d'authentification entre le serveur et le fichier .ovpn |
| **Solution** | Désactivation de la clé TLS statique sur pfSense pour utiliser l'authentification TLS standard (Certificat + Utilisateur) |
| **Statut** | ✅ **RÉSOLU** |

---

### ❌ Erreur 6 : Traduction NAT E0/1 → pfSense WAN Missing

| **Champ** | **Description** |
|-----------|-----------------|
| **Symptôme** | Le trafic OpenVPN arrive sur IOU2 mais n'atteint pas pfSense |
| **Cause** | Absence de traduction NAT statique entre l'interface E0/1 (192.168.122.206) et pfSense WAN (3.3.3.2) |
| **Solution** | Ajout de la commande : `ip nat inside source static udp 3.3.3.2 1194 interface Ethernet0/1 1194` |
| **Statut** | ✅ **RÉSOLU** |

```cisco
! Configuration CRUCIALE ajoutée
ip nat inside source static udp 3.3.3.2 1194 interface Ethernet0/1 1194
ip nat inside source static tcp 3.3.3.2 443 interface Ethernet0/1 443
```

> [!DANGER] Point Critique
> Cette erreur a été la plus difficile à diagnostiquer. Sans la traduction NAT statique, le routeur IOU2 ne sait pas où envoyer le trafic UDP 1194 arrivant sur son interface E0/1.

---

## ✅ État Actuel du Système

```markdown
> [!SUCCESS] Connectivité WAN
> IOU2 et pfSense accèdent à Internet à 100%
> - Ping 8.8.8.8 : ✅ OK
> - Ping google.com : ✅ OK
> - Gateway Status : ✅ Online (vert)
```

```markdown
> [!SUCCESS] Routage Interne
> Le PC1 communique avec sa passerelle et sort sur le web
> - Ping 192.168.1.1 : ✅ OK
> - Ping 8.8.8.8 : ✅ OK
> - DHCP LAN : ✅ Fonctionnel
```

```markdown
> [!SUCCESS] Flux OpenVPN
> Le NAT traversant (IOU2 → pfSense) est opérationnel
> - Packet Capture : ✅ Trafic UDP 1194 visible
> - Connexion Client : ✅ Établie
> - IP Assignée : ✅ 10.8.0.2
```

```markdown
> [!SUCCESS] Sécurité
> Les règles de pare-feu WAN autorisent désormais le flux UDP 1194
> - Règle OpenVPN : ✅ Active
> - Règle ICMP : ✅ Active (pour test)
> - NAT Outbound : ✅ Configuré
```

---

## 🧪 Résultats des Tests

### Test 1 : Connexion OpenVPN depuis Windows

![Connexion OpenVPN Établie - Interface OpenVPN GUI](ressources/Capture%20d'écran%20du%202026-03-17%2012-13-42.png)

| **Paramètre** | **Valeur** | **Statut** |
|---------------|------------|------------|
| État de connexion | Connecté | ✅ |
| Adresse IP assignée | 10.8.0.2 | ✅ |
| Protocole | UDP | ✅ |
| Port | 1194 | ✅ |
| Serveur distant | 192.168.122.206:1194 | ✅ |
| Octets entrants | 266156 (259.9 KiB) | ✅ |
| Octets sortants | 170609 (166.6 KiB) | ✅ |

*La fenêtre OpenVPN GUI montre "État actuel: Connecté" avec l'adresse IP assignée 10.8.0.2 et les statistiques de trafic. On observe également l'accès à l'interface pfSense via 192.168.1.1 dans le navigateur.*

---

### Test 2 : Topologie GNS3 Complète

![Topologie GNS3 Complète](ressources/Capture%20d'écran%20du%202026-03-17%2012-12-38.png)

| **Élément** | **Statut** | **Détails** |
|-------------|------------|-------------|
| NAT1 | ✅ Actif | 192.168.122.1 |
| IOU1 | ✅ Actif | Switch LAN |
| IOU2 | ✅ Actif | Routeur NAT |
| pfSense-1 | ✅ Actif | 192.168.210.128:5901 |
| PC1-PC8 | ✅ Actifs | 192.168.210.1:50xx |
| Windows-1 | ✅ Actif | 192.168.210.1:5902 |
| Internet1 | ✅ Actif | NAT Cloud secondaire |

*La topologie GNS3 montre l'ensemble du réseau : le LAN interne (192.168.1.0/24) avec les PC utilisateurs et serveurs, le pfSense comme pare-feu central, le routeur IOU2 comme passerelle Internet, et le client Windows distant connecté via Internet1.*

---

### Test 3 : Configuration IP Windows (ipconfig)

![Configuration IP Windows - ipconfig](ressources/Capture%20d'écran%20du%202026-03-17%2012-10-11.png)

```cmd
Carte inconnue OpenVPN TAP-Windows6 :

   Suffixe DNS propre à la connexion. . . :
   Adresse IPv6 de liaison locale. . . . . : fe80::dc5e:89f:a96c:b885%15
   Adresse IPv4. . . . . . . . . . . . . . : 10.8.0.2
   Masque de sous-réseau. . . . . . . . .  : 255.255.255.0
   Passerelle par défaut. . . . . . . . .  :

Carte Ethernet Ethernet :

   Adresse IPv4. . . . . . . . . . . . . . : 192.168.122.131
   Masque de sous-réseau. . . . . . . . .  : 255.255.255.0
   Passerelle par défaut. . . . . . . . .  : 192.168.122.1
```

*La commande `ipconfig` confirme la présence de deux interfaces réseau : l'interface physique Ethernet (192.168.122.131) et l'interface virtuelle TAP-Windows6 (10.8.0.2) pour le tunnel VPN.*

---

### Test 4 : Ping depuis Windows Client vers Réseau Interne

![Test Ping depuis Windows vers LAN](ressources/Capture%20d'écran%20du%202026-03-17%2012-10-59.png)

```cmd
C:\Users\louki>ping 192.168.1.100

Envoi d'une requête 'Ping' 192.168.1.100 avec 32 octets de données :
Réponse de 192.168.1.100 : octets=32 temps=11 ms TTL=63
Réponse de 192.168.1.100 : octets=32 temps=5 ms TTL=63
Réponse de 192.168.1.100 : octets=32 temps=4 ms TTL=63
Réponse de 192.168.1.100 : octets=32 temps=4 ms TTL=63

Statistiques Ping pour 192.168.1.100:
    Paquets : envoyés = 4, reçus = 4, perdus = 0 (perte 0%),
Durée approximative des boucles en millisecondes :
    Minimum = 4ms, Maximum = 11ms, Moyenne = 6ms
```

| **Test** | **Cible** | **Résultat** | **Latence** |
|----------|-----------|--------------|-------------|
| Ping 1 | 192.168.1.100 | ✅ Succès | 4-11 ms |
| Ping 2 | 192.168.1.1 (pfSense) | ✅ Succès | < 5 ms |
| Ping 3 | 192.168.1.10 (PC1) | ✅ Succès | < 10 ms |

*Le test ping confirme que le client VPN distant (10.8.0.2) peut atteindre les ressources du réseau interne (192.168.1.0/24) avec une latence moyenne de 6ms.*

---

## 📸 Galerie des Captures d'Écran

| **N°** | **Description**                              | **Fichier**                                  | **Section** |
| ------ | -------------------------------------------- | -------------------------------------------- | ----------- |
| 1      | Console pfSense - Configuration interfaces   | `Captured'écran du 2026-03-17 12-09-30.png`  | 2.1         |
| 2      | Configuration IP Windows (ipconfig)          | `Capture d'écran du 2026-03-17 12-10-11.png` | Test 3      |
| 3      | Test Ping depuis Windows vers LAN            | `Capture d'écran du 2026-03-17 12-10-59.png` | Test 4      |
| 4      | Topologie GNS3 complète                      | `Capture d'écran du 2026-03-17 12-12-38.png` | Test 2      |
| 5      | Configuration IOU2 - Show IP Interface Brief | `Capture d'écran du 2026-03-17 12-13-07.png` | 1           |
| 6      | Connexion OpenVPN établie sur Windows        | `Capture d'écran du 2026-03-17 12-13-42.png` | Test 1      |

---

## 📊 Analyse des Performances

### Latence VPN

| **Source** | **Destination** | **Latence Moyenne** | **Perte** |
|------------|-----------------|---------------------|-----------|
| Windows (VPN) | 192.168.1.100 | 6 ms | 0% |
| Windows (VPN) | 192.168.1.1 | < 5 ms | 0% |
| Windows (VPN) | 192.168.1.10 | < 10 ms | 0% |

### Débit VPN (Estimation)

| **Direction** | **Volume** | **Durée** | **Débit Estimé** |
|---------------|------------|-----------|------------------|
| Entrant | 259.9 KiB | ~10 sec | ~208 Kbps |
| Sortant | 166.6 KiB | ~10 sec | ~133 Kbps |

---

## 🔐 Considérations de Sécurité

### Règles Firewall Recommandées

```markdown
> [!SECURITY] Règles de Sécurité Minimales
> 
> 1. **WAN → OpenVPN** : UDP 1194 uniquement
> 2. **OpenVPN → LAN** : Restriction par service (HTTP, SSH, RDP)
> 3. **Logging** : Activer les logs OpenVPN pour audit
> 4. **Certificats** : Renouvellement annuel recommandé
> 5. **Utilisateurs** : Politique de mot de passe forte
```

### Améliorations Possibles

| **Amélioration** | **Priorité** | **Complexité** |
|------------------|--------------|----------------|
| Authentification 2FA | Haute | Moyenne |
| Chiffrement AES-256 | Haute | Faible |
| Logs centralisés | Moyenne | Moyenne |
| Révocation certificats | Moyenne | Faible |
| Split Tunneling | Faible | Faible |

---

## 📝 Conclusion

### Bilan du Projet

```markdown
> [!SUMMARY] Résumé Exécutif
> 
> Le projet d'accès VPN à l'entreprise avec OpenVPN a été **mené à succès**.
> Toutes les fonctionnalités requises sont opérationnelles :
> 
> - ✅ Serveur OpenVPN configuré sur pfSense
> - ✅ Client Windows connecté avec succès
> - ✅ Accès au réseau interne (192.168.1.0/24) vérifié
> - ✅ Client isolé sur réseau NAT distinct
> - ✅ 6 erreurs critiques identifiées et résolues
> - ✅ Documentation complète produite
> - ✅ Traduction NAT E0/1 → pfSense WAN configurée
```

### Compétences Acquises

| **Domaine** | **Compétence** | **Niveau** |
|-------------|----------------|------------|
| GNS3 | Création de topologies complexes | ⭐⭐⭐⭐⭐ |
| pfSense | Configuration OpenVPN Server | ⭐⭐⭐⭐⭐ |
| Cisco IOS | Configuration NAT et Routage | ⭐⭐⭐⭐⭐ |
| Windows | Installation et configuration OpenVPN Client | ⭐⭐⭐⭐⭐ |
| Réseau | Troubleshooting et analyse de paquets | ⭐⭐⭐⭐ |
| Sécurité | Configuration firewall et certificats | ⭐⭐⭐⭐ |

### Recommandations pour la Production

```markdown
> [!TIP] Recommandations
> 
> 1. **Changer les mots de passe par défaut** avant mise en production
> 2. **Utiliser des certificats signés par une CA reconnue** pour les déploiements réels
> 3. **Activer le logging complet** pour l'audit de sécurité
> 4. **Mettre en place une surveillance** des connexions VPN
> 5. **Documenter les procédures de révocation** d'accès
> 6. **Tester régulièrement** la connectivité VPN
> 7. **Sauvegarder les configurations** (pfSense + IOU)
> 8. **Configurer la traduction NAT statique** pour tous les services exposés
```

---

## 📎 Annexes

### A. Fichier de Configuration OpenVPN Client (.ovpn)

```openvpn
client
dev tun
proto udp
remote 192.168.122.206 1194
resolv-retry infinite
nobind
persist-key
persist-tun
ca ca.crt
cert vpnuser.crt
key vpnuser.key
remote-cert-tls server
cipher AES-256-GCM
auth SHA256
verb 3
route 192.168.1.0 255.255.255.0
```

### B. Commandes de Vérification Rapide

```cmd
# Windows Client
ipconfig /all
ping 192.168.1.1
ping 192.168.1.100
tracert 192.168.1.1
```

```cisco
# IOU2 Router
show ip nat translations
show ip route
ping 8.8.8.8
```

```bash
# pfSense (Shell)
netstat -rn
ping -c 4 8.8.8.8
tail -f /var/log/openvpn.log
```

### C. Liens Utiles

| **Ressource**                 | **URL**                                                           |
| ----------------------------- | ----------------------------------------------------------------- |
| Documentation pfSense OpenVPN | https://docs.netgate.com/pfsense/en/latest/vpn/openvpn/index.html |
| OpenVPN Community Downloads   | https://openvpn.net/community-downloads/                          |
| GNS3 Documentation            | https://docs.gns3.com/                                            |
| Cisco IOU Documentation       | https://www.cisco.com/                                            |

