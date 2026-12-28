# RAPPORT DE DÉPLOIEMENT TECHNIQUE

**Projet :** Conception et sécurisation d'une infrastructure de services Web sous GNS3

**Auteur :** A. LOUKI - _Ingénieur Réseaux et Systèmes Junior_

**Superviseur :** Said OUCHRIF

**Date :** 18 Mars 2026

## 1. Contexte et Objectifs

Dans le cadre de la modernisation de l'infrastructure réseau de la société **Computime SARL**, ce projet a pour objectif de concevoir, déployer et sécuriser un environnement de services intranet.

Les objectifs techniques de cette maquette sont les suivants :

1. **Déploiement applicatif :** Mise en production d'un serveur web Apache sous environnement Linux (Ubuntu).
    
2. **Résolution de noms :** Implémentation d'un service DNS local pour abstraire l'adressage IP et faciliter l'accès utilisateur via le FQDN `www.computime.my`.
    
3. **Sécurité périmétrique et accès distant :** Intégration d'une appliance pfSense assurant les rôles de pare-feu, de serveur DHCP et de concentrateur VPN (OpenVPN) pour garantir un accès chiffré aux collaborateurs distants.
    

## 2. Architecture Technique

L'infrastructure a été virtualisée et orchestrée via la plateforme **GNS3**. Elle simule une séparation logique entre le réseau local d'entreprise (LAN) et les accès extérieurs (WAN).

**Plan d'adressage statique et composants :**

- **Pare-feu / Routeur (pfSense-1) :** Interface LAN `192.168.1.1` (Passerelle par défaut).
    
- **Serveur Web (ServerWeb - Ubuntu Docker) :** `192.168.10.102`.
    
- **Serveur DNS (DNS-1 - Docker) :** `192.168.1.100`.
    
- **Postes Clients :** * _Client 1 (Interne)_ : Conteneur Firefox, adressage DHCP (réseau `192.168.10.0/24`).
    
    - _Client 2 (Externe)_ : Machine virtuelle Windows 10 (windows-1), simulant un télétravailleur.
        

_Figure 1 : Topologie réseau globale sous GNS3_

![Topologie GNS3](ressources/Capture%20d'écran%20du%202026-03-18%2010-41-38.png)

## 3. Implémentation des Services

### 3.1. Infrastructure Web (Apache2)

Le choix du serveur HTTP s'est porté sur Apache2 pour sa robustesse.

- **Mise en condition opérationnelle :** Mise à jour des dépôts (APT) et installation du daemon `apache2`.
    
- **Déploiement de l'application :** Le fichier `/var/www/html/index.html` a été remplacé par une charte graphique HTML5/CSS3 développée spécifiquement pour Computime SARL, offrant une interface responsive et moderne.
    

### 3.2. Service de Résolution de Noms (DNS)

Afin de router les requêtes HTTP internes vers le serveur web sans dépendre de l'IP statique, le service `dnsmasq` a été configuré sur le conteneur DNS.

- **Enregistrement DNS :** Ajout de l'entrée A liant l'IP `192.168.10.102` au nom de domaine qualifié (FQDN) `www.computime.my` via le fichier système `/etc/hosts`.
    

### 3.3. Concentration VPN et Routage (pfSense)

L'appliance pfSense centralise la sécurité des flux.

- **Services d'infrastructure :** Activation du service DHCP sur l'interface LAN pour provisionner dynamiquement les clients internes, avec `192.168.1.100` défini comme serveur DNS primaire.
    
- **Tunneling OpenVPN :** Génération d'une autorité de certification (CA) interne, création d'un serveur OpenVPN (UDP/1194), et configuration d'un compte utilisateur (`vpnuser`). Le paquet `OpenVPN Client Export` a été utilisé pour générer le profil client standardisé (`.ovpn`).
    

## 4. Cahier de Recette et Validation (Tests)

Cette phase permet de certifier le bon fonctionnement de chaque brique technologique avant la mise en production.

### 4.1. Validation des services internes

**Test 1 : État du démon Apache**

Le service web a été contrôlé en ligne de commande. Il est actif et en écoute sur le port 80.

![Statut Apache2](ressources/Capture%20d'écran%20du%202026-03-18%2010-43-01.png)

**Test 2 : Accès Web Direct (IP)**

Requête HTTP effectuée depuis le Client 1 vers l'adresse `192.168.10.102`. Le rendu HTML/CSS est conforme aux attentes.

![Page Web via IP](ressources/Capture%20d'écran%20du%202026-03-18%2010-42-11.png)

**Test 3 : Résolution de noms (DNS)**

L'interrogation du serveur DNS local via l'utilitaire `dig` confirme la résolution de la zone `www.computime.mi` vers l'IP cible. Le temps de réponse est optimal (0 msec).

![Test DIG DNS](ressources/Capture%20d'écran%20du%202026-03-18%2010-43-28.png)

**Test 4 : Accès Web via FQDN**

Le navigateur du Client 1 résout correctement le nom de domaine local et affiche la page d'accueil de l'entreprise.

![Test Web via DNS](ressources/Capture%20d'écran%20du%202026-03-18%2010-41-50.png)

### 4.2. Validation des accès distants (VPN)

**Test 5 : Établissement du tunnel crypté**

Le profil `.ovpn` (illustré ci-dessous avec les directives de chiffrement AES-256-GCM) a été importé sur le Client Windows distant.

![Fichier config OVPN](ressources/Capture%20d'écran%20du%202026-03-18%2010-53-14.png)

La connexion est un succès. L'interface virtuelle `OpenVPN TAP-Windows6` a bien reçu une adresse IP dans le sous-réseau VPN (`10.0.8.2`).

![IPConfig Windows VPN](ressources/Capture%20d'écran%20du%202026-03-18%2010-53-58.png)

**Test 6 : Routage intra-tunnel et accès applicatif**

Depuis le Client Windows connecté au VPN, la page `www.computime.my` est parfaitement accessible, prouvant que le routage entre le réseau VPN et le LAN d'entreprise est opérationnel au niveau du pare-feu pfSense.

## 5. Analyse des Incidents et Résolutions (Troubleshooting)

Lors du déploiement, plusieurs points de blocage ont été identifiés et résolus de manière méthodique :

|   |   |   |
|---|---|---|
|**Incident Identifié**|**Diagnostic / Cause Racine**|**Mesure Corrective Appliquée**|
|**Défaut de résolution de paquets (apt update)**|Le conteneur Ubuntu n'avait pas de route par défaut vers Internet.|Configuration de la passerelle par défaut vers l'interface LAN du pfSense (`192.168.1.1`).|
|**Échec de la résolution DNS côté client**|Le client DHCP recevait un serveur DNS public (`8.8.8.8`) en priorité absolue.|Modification du bail DHCP sur pfSense pour forcer le DNS local (`192.168.1.100`) en DNS Primaire.|
|**Trafic VPN bloqué (Time Out)**|Politique implicite _Deny All_ sur la nouvelle interface VPN du pfSense.|Création d'une règle explicite _Pass_ (Any to Any) dans l'onglet `Firewall > Rules > OpenVPN`.|
|**Instabilité DNS au redémarrage**|Le fichier `/etc/resolv.conf` était écrasé dynamiquement par le client DHCP de l'OS.|Implémentation d'une configuration statique stricte et verrouillage du fichier.|

## 6. Conclusion et Perspectives

L'infrastructure déployée répond intégralement au cahier des charges initial. L'architecture garantit à la fois la disponibilité locale des services intranet et la sécurité des accès nomades grâce au tunneling OpenVPN.

**Perspectives d'évolution (V2) :**

- **Sécurisation des flux web :** Implémentation d'un certificat SSL/TLS (HTTPS) sur le serveur Apache.
    
- **Haute Disponibilité :** Mise en place d'un second serveur web derrière un composant de répartition de charge (Load Balancer de type HAProxy).
    
- **Supervision :** Déploiement d'un agent de monitoring (ex: Zabbix ou Prometheus) pour surveiller la santé des conteneurs.