---
titre: Rapport d'Infrastructure Active Directory et Déploiement GPO
auteur: Abdel-hamid Mahamat Louki
date: 2026-05-19
entreprise: Computime
tags: [ #ActiveDirectory, #WindowsServer, #GPO, #DeploiementMSI, #Obsidian ]
---

# 🛡️ Rapport d'Infrastructure : Déploiement et Sécurisation Active Directory

Ce document constitue la base de connaissances et le rapport détaillé des travaux pratiques de mise en place d'une infrastructure Active Directory centralisée pour le domaine `computime.local`. 

Il détaille les concepts (le "quoi"), les justifications architecturales (le "pourquoi") et les procédures techniques (le "comment") pour la structuration de l'annuaire, le déploiement de logiciels et la sécurisation par stratégies de groupe.

---

## 📌 1. Concepts Fondamentaux (Le Quoi et le Pourquoi)

* **Active Directory (AD) :** C'est l'annuaire de l'entreprise. Il centralise les identifiants, les ordinateurs et les règles de sécurité. **Pourquoi ?** Pour éviter d'aller configurer chaque PC un par un.
* **Unité d'Organisation (OU) :** Ce sont des dossiers logiques dans l'AD (ex: `POSTES`, `Employes`). **Pourquoi ?** Elles permettent de ranger les objets pour leur appliquer des stratégies (GPO) spécifiques (ex: on ne donne pas les mêmes règles aux administrateurs et aux clients).
* **Stratégie de Groupe (GPO) :** Un ensemble de règles de configuration (sécurité, restrictions, installation de logiciels). **Pourquoi ?** Pour imposer une politique de manière forcée et automatique sur le réseau.
* **Chemin UNC (`\\serveur\dossier`) :** C'est l'adresse réseau universelle d'un fichier. **Pourquoi ?** Lors d'un déploiement, si on indique `C:\Packages`, le PC client cherchera sur son *propre* disque `C:`. Le chemin UNC lui indique d'aller chercher sur le réseau.

---

## 🗂️ 2. Structuration de l'Annuaire

### L'Unité d'Organisation POSTES
Pour cibler les déploiements logiciels uniquement sur les machines de travail (et non sur les serveurs), une OU spécifique a été créée.

* **Comment :** Depuis la console *Utilisateurs et ordinateurs Active Directory*, création de l'OU `POSTES` et déplacement de la machine cliente `PC1` à l'intérieur.
![OU POSTES avec PC1](Capture%20d'écran%202026-05-18%20155343.png)
*Figure : Le poste PC1 est correctement placé dans l'OU POSTES.*

---

## 📦 3. Déploiement Automatique de Logiciel (Firefox MSI)

L'objectif est d'installer Mozilla Firefox de manière silencieuse et automatique sur tous les postes de l'entreprise avant même que l'utilisateur n'ouvre sa session.

### 3.1 Création et Sécurisation du Partage Réseau
* **Quoi :** Création d'un dossier partagé `C:\Packages` sur le serveur `DC1` (version Core).
* **Pourquoi :** Les PC clients doivent pouvoir télécharger le fichier `.msi` via le réseau avec les droits "Lecture".
* **Comment :** Exécution de la commande PowerShell `New-SmbShare` sur le serveur pour partager le dossier.
![Creation du partage en PowerShell](Capture%20d'écran%202026-05-18%20154000.png)
*Figure : Création du partage réseau "Packages" via PowerShell sur Server Core.*

### 3.2 Vérification de l'accès UNC
* **Pourquoi :** Il est impératif de vérifier que le client accède au package par le réseau avant de configurer la GPO.

![Vérification du chemin UNC](Capture%20d'écran%202026-05-18%20154924.png)
*Figure : Accès réussi au package d'installation via le chemin réseau UNC `\\dc1\Packages`.*

### 3.3 Création et Liaison de la GPO
* **Quoi :** Création de la GPO `Deploiement_firefox` et liaison à l'OU `POSTES`.
* **Comment :** Depuis la *Gestion de stratégie de groupe*, liaison de la GPO directement sur le dossier contenant les ordinateurs cibles.
![Liaison de la GPO](Capture%20d'écran%202026-05-18%20155558.png)
*Figure : La stratégie est active et liée à l'OU POSTES.*

### 3.4 Configuration du Package MSI (Mode Attribué)
* **Pourquoi la section "Configuration Ordinateur" ?** En plaçant le logiciel ici, il s'installe sur le système de la machine. N'importe quel utilisateur qui se connectera à ce PC aura Firefox. Si on l'avait mis dans "Configuration Utilisateur", il suivrait l'utilisateur sur n'importe quel PC, ce qui sature le réseau.
![GPO Firefox Attribué](Capture%20d'écran%202026-05-18%20155947.png)
*Figure : Le package est configuré en mode "Attribué" avec la source réseau exacte.*

### 3.5 Application et Déclenchement
* **Comment :** Utilisation de la commande `gpupdate /force` sur le client.
* **Explication du message :** L'invite de commande indique qu'un redémarrage est requis. **Pourquoi ?** Parce qu'une installation logicielle de type "Ordinateur" modifie des fichiers système protégés. Windows ne peut le faire qu'au démarrage (avant l'ouverture de session).
![Mise à jour et redémarrage GPO](Capture%20d'écran%202026-05-18%20160434.png)
*Figure : Avertissement système indiquant qu'un redémarrage est nécessaire pour appliquer l'installation logicielle.*

---

## 🔒 4. Stratégies de Sécurité et Restrictions (GPO Supplémentaires)

Ces stratégies ont été mises en place pour verrouiller le système et garantir la conformité de l'entreprise.

### 4.1 Restriction : Bloquer le Panneau de Configuration
* **Quoi :** Interdire l'accès aux paramètres Windows pour les utilisateurs standards.
* **Pourquoi :** Éviter que les employés ne dérèglent leur outil de travail (réseau, affichage, désinstallation de programmes).
![](Capture%20d'écran%202026-05-12%20122902.png)
![Recherche de la règle CP](Capture%20d'écran%202026-05-12%20123027.png)
![Activation de la règle CP](Capture%20d'écran%202026-05-12%20123027.png)
![Validation de la règle CP](Capture%20d'écran%202026-05-12%20123110.png)
*Figures : Cheminement et activation de la restriction du panneau de configuration dans la GPO.*

### 4.2 Gouvernance : Politique de Mots de Passe
* **Quoi :** Modification de la `Default Domain Policy` pour imposer des règles strictes.
* **Pourquoi :** Protéger l'Active Directory contre les attaques par force brute ou les mots de passe triviaux.
* **Comment :** Exigence de complexité activée et longueur minimale fixée à 8 caractères.

![Chemin Stratégie MDP](Capture%20d'écran%202026-05-12%20121610.png)
![Configuration MDP](Capture%20d'écran%202026-05-12%20121803.png)
*Figures : Configuration de la robustesse des mots de passe sur l'ensemble du domaine.*

### 4.3 Conformité : Message Interactif d'Avertissement
* **Quoi :** Afficher un texte légal avant que l'utilisateur ne tape son mot de passe.
* **Pourquoi :** Pour des raisons de conformité et juridiques (dissuasion des accès non autorisés).
* **Comment :** Configuration des paramètres de sécurité locaux (Titre + Contenu du message).

![Configuration du texte du message](Capture%20d'écran%202026-05-12%20123154.png)
![Résultat Message Interactif](Capture%20d'écran%202026-05-12%20123652.png)
*Figures : Saisie du message de conformité et affichage effectif sur l'écran de verrouillage du client Windows 10.*

---
**Fin du rapport.**
