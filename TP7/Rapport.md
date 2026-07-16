
---
titre: Déploiement et Sécurisation Active Directory (GNS3 & VMware)
auteur: Abdel-hamid Mahamat Louki - Élève Ingénieur en Informatique
date: 2026-05-12
tags: [ #ActiveDirectory, #WindowsServer, #GPO, #GNS3, #AdministrationSystème, #Computime ]
---

# 🛡️ Déploiement et Sécurisation d'une Infrastructure Active Directory

## 📌 1. Contexte et Objectifs du Projet
Ce rapport détaille la mise en place d'une infrastructure réseau d'entreprise pour le domaine `computime.local`. Réalisé dans un environnement de virtualisation imbriquée (**GNS3 + VMware Workstation**), ce projet simule un environnement de production réel.

**Objectifs techniques :**
- Déployer un Contrôleur de Domaine sous **Windows Server Core** (optimisation des ressources).
- Configurer les services fondamentaux : IP statique et DNS.
- Intégrer un poste client Windows 10 et le gérer à distance via les outils **RSAT**.
- Structurer l'annuaire (OU, Utilisateurs, Ordinateurs).
- Sécuriser le parc via des **Stratégies de Groupe (GPO)** ciblées.

---

## ⚙️ 2. Déploiement des Services de Base (Serveur Core)

### 2.1 Configuration Réseau Initiale
Un contrôleur de domaine nécessite obligatoirement une adresse IP statique et doit résoudre son propre service DNS.

**Procédure (via PowerShell) :**
```powershell
# Attribution de l'IP statique
New-NetIPAddress -InterfaceAlias "Ethernet0" -IPAddress 192.168.10.10 -PrefixLength 24 -DefaultGateway 192.168.10.1

# Configuration du serveur DNS sur la boucle locale
Set-DnsClientServerAddress -InterfaceAlias "Ethernet0" -ServerAddresses 127.0.0.1
```

_Note : Dans un environnement GNS3 isolé, une passerelle par défaut factice (192.168.10.1) est parfois nécessaire pour valider la configuration réseau de Windows._

### 2.2 Installation des Rôles et Promotion

Sur Windows Server Core, l'installation se fait sans interface graphique via des cmdlets PowerShell.

PowerShell

```
# 1. Installation des binaires AD DS et DNS
Install-WindowsFeature -Name AD-Domain-Services, DNS -IncludeManagementTools

# 2. Promotion en Contrôleur de Domaine (Création de la forêt)
Install-ADDSForest -DomainName "computime.local" -Force
```

Le serveur redémarre automatiquement. Le domaine `computime.local` est désormais opérationnel.

---

## 💻 3. Intégration du Client et Administration à Distance

### 3.1 Jonction au Domaine

Le poste client Windows 10 (`PC1`) doit utiliser l'adresse IP du serveur (`192.168.10.10`) comme serveur DNS principal pour localiser le contrôleur de domaine.

La machine est ensuite jointe au domaine via `Paramètres > Système > À propos de > Paramètres avancés > Nom de l'ordinateur`.

### 3.2 Outils RSAT (Remote Server Administration Tools)

Le serveur étant en version "Core", l'administration se fait depuis le poste client `PC1` (connecté avec le compte `COMPUTIME\Administrator`).

- Installation de la fonctionnalité facultative Windows : **RSAT : Outils Active Directory Domain Services et Lightweight Directory Services**.
    

---

## 🗂️ 4. Structuration de l'Annuaire (Active Directory)

Une bonne architecture d'Unité d'Organisation (OU) est indispensable pour cibler efficacement les GPO.

1. **Création des OUs :** Création des dossiers logiques `Admins`, `Employes` et `Clients` depuis la console _Utilisateurs et ordinateurs Active Directory_.
    
2. **Déplacement des objets :** Le poste `PC1` a été déplacé du conteneur par défaut `Computers` vers l'OU `Clients`.
    
3. **Création des utilisateurs :** Création des comptes `user1` et `user2` dans l'OU `Employes`.
    

---

## 🔒 5. Déploiement des Stratégies de Groupe (GPO)

### 5.1 GPO 1 : Restriction de l'environnement (GPO_Block_CP)

**Objectif :** Empêcher les employés de modifier les paramètres du poste de travail.

- **Cible :** Liée à l'OU `Employes` (ou `Clients` avec Loopback Processing).
    
- **Chemin :** _Configuration utilisateur > Modèles d'administration > Panneau de configuration_.
    
- **Paramètre :** `Interdire l'accès au Panneau de configuration et à l’application Paramètres du PC` -> **Activé**.
    

### 5.2 GPO 2 : Politique Globale de Mots de Passe

**Objectif :** Renforcer la sécurité des accès pour toute l'entreprise.

- **Cible :** Modification de la `Default Domain Policy` (Racine du domaine).
    
- **Chemin :** _Configuration ordinateur > Stratégies > Paramètres Windows > Paramètres de sécurité > Stratégies de comptes > Stratégie de mot de passe_.
    
- **Paramètres :**
    
    - Longueur minimale du mot de passe : **8 caractères**.
        
    - Le mot de passe doit respecter des exigences de complexité : **Activé**.
        

### 5.3 GPO 3 : Message d'Avertissement Légal

**Objectif :** Afficher un message de sécurité avant toute ouverture de session.

- **Cible :** `Default Domain Policy`.
    
- **Chemin :** _Configuration ordinateur > Paramètres de sécurité > Stratégies locales > Options de sécurité_.
    
- **Paramètres :**
    
    - Ouverture de session interactive : titre du message... -> **AVERTISSEMENT COMPUTIME**.
        
    - Ouverture de session interactive : contenu du message... -> **Accès strictement réservé au personnel autorisé.**
        

_Validation : L'application des stratégies a été forcée via `gpupdate /force` sur le poste client, confirmant le bon fonctionnement des restrictions._

---

## 🧠 6. Base de Connaissances et Troubleshooting (Knowledge Base)

Cette section documente les incidents rencontrés lors du maquettage et leurs résolutions, servant de référentiel technique pour les futures architectures.

### 🔴 Problème 1 : Conflit d'adaptateur réseau dans GNS3 (Erreur NAT)

- **Symptôme :** GNS3 refuse de lier la VM VMware au switch GNS3 avec l'erreur "Attachment 'nat' is already configured".
    
- **Cause :** VMware verrouille la carte réseau de la VM lorsqu'elle est configurée sur un réseau spécifique (NAT) ou si la machine est allumée/suspendue.
    
- **Résolution :** 1. Éteindre complètement la VM.
    
    2. Dans VMware : Passer la carte réseau en `Custom (Specific virtual network)` ou autoriser GNS3 dans les préférences réseau.
    
    3. Effectuer le câblage dans GNS3 _avant_ de démarrer les machines.
    

### 🔴 Problème 2 : Échec du `gpupdate /force` (Désynchronisation Horloge / Kerberos)

- **Symptôme :** Erreur Kerberos indiquant que l'horloge n'est pas synchronisée, empêchant le téléchargement des GPO.
    
- **Cause :** Active Directory utilise Kerberos, qui tolère un décalage horaire maximal de 5 minutes entre le client et le serveur. Dans un environnement virtualisé, les VMware Tools forcent parfois l'horloge de l'hôte physique, créant un conflit avec l'heure dictée par le Contrôleur de Domaine.
    
- **Résolution :**
    
    1. Vérifier que les fuseaux horaires (Time Zones) sont strictement identiques sur Server Core (`sconfig > 9`) et le Client Windows 10.
        
    2. Désactiver l'option `Synchronize guest time with host` dans les paramètres des VMware Tools de chaque VM.
        
    3. Forcer la synchronisation côté client via CMD : `net stop w32time`, `net start w32time`, puis `w32tm /resync`.
        

### 💡 Concept Clé : Piège d'application GPO (Ordinateur vs Utilisateur)

- **Constat :** Une GPO configurant un paramètre "Utilisateur" (ex: bloquer le panneau de configuration) ne s'applique pas par défaut si elle est liée uniquement à une OU contenant des "Ordinateurs" (ex: OU `Clients`).
    
- **Bonne pratique :** Lier les GPO "Utilisateur" aux OU contenant les comptes utilisateurs (ex: OU `Employes`). Si l'on souhaite forcer une règle utilisateur sur des machines spécifiques (ex: des PC en libre-service), il faut activer l'option **Traitement par boucle de rappel de la stratégie de groupe (Loopback Processing)** dans les paramètres ordinateur de la GPO.