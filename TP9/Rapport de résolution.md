# Rapport de Laboratoire : Architecture SAN iSCSI avec VMware ESXi et TrueNAS

## 1. Architecture et Objectifs
Ce laboratoire fait suite au déploiement initial et a pour objectif de configurer un réseau de stockage (SAN) utilisant le protocole **iSCSI** (partage en mode bloc). L'hyperviseur ESXi utilisera cet espace pour créer un Datastore performant formaté en **VMFS**, puis nous testerons l'accès au niveau bloc depuis un client Windows.

* **Réseau :** VMnet2 (Host-Only) - `192.168.100.0/24`
* **ESXi (Initiator) :** `192.168.100.100`
* **TrueNAS (Target) :** `192.168.100.10`
* **Windows (Client) :** `192.168.100.2`

---

## 2. Configuration du Serveur de Stockage (TrueNAS)

### Étape 4 : Création du ZVOL
Contrairement au NFS qui utilise un dossier (Dataset), l'iSCSI nécessite un volume de blocs virtuels. Création du ZVOL nommé `ESXI-DATASTORE` au sein du Pool principal.

![](ressources/Capture%20d'écran%202026-06-22%20101011.png)

### Étape 5 : Activation du service iSCSI
Démarrage du démon iSCSI dans les paramètres de TrueNAS et activation de l'option "Auto Start" pour une persistance au redémarrage.

![](ressources/Capture%20d'écran%202026-06-22%20101119.png)

### Étapes 6 à 10 : Configuration de la topologie iSCSI
Le protocole iSCSI demande une configuration par composants logiques pour sécuriser et router le stockage.

**1. Le Portal (Portail) :** Création de `portal1` pour indiquer à TrueNAS d'écouter les requêtes iSCSI sur le réseau.
![](ressources/Capture%20d'écran%202026-06-22%20102052.png)

**2. L'Initiator (Initiateur) :** Création du groupe d'autorisation (ID 1) réglé sur "Allow all initiators" pour permettre à l'ESXi de se connecter librement (configuration typique de labo).
![](ressources/Capture%20d'écran%202026-06-22%20102453.png)

**3. La Target (Cible) :** Création de la cible réseau `esxi-target` avec son adresse unique IQN.
![](ressources/Capture%20d'écran%202026-06-22%20103308.png)

**4. L'Extent (Étendue) :** Création de `extent-esxi` de type "Device", pointant directement vers le disque brut virtuel (le ZVOL créé à l'étape 4).
![](ressources/Capture%20d'écran%202026-06-22%20103632.png)

**5. L'Association :** Liaison logique finale entre la Target (`esxi-target`) et l'Extent (`extent-esxi`) pour exposer les données sur le réseau.
![](ressources/Capture%20d'écran%202026-06-22%20103954.png)

---

## 3. Configuration de l'Hyperviseur (ESXi)

### Étape 11 : Test de connectivité
Depuis la console d'administration de l'ESXi, validation du routage réseau en "pingant" l'adresse IP du serveur TrueNAS (`192.168.100.10`).

![](ressources/Capture%20d'écran%202026-06-22%20104359.png)

### Étape 12 : Ajout de l'Adaptateur Logiciel iSCSI
Dans l'interface vSphere Host Client, activation de l'adaptateur iSCSI logiciel (`vmhba65`) pour permettre à la carte réseau standard de traiter les trames SCSI.

![](ressources/Capture%20d'écran%202026-06-22%20105125.png)

### Étapes 13 & 14 : Découverte Dynamique et Rescan
Configuration de la cible dans l'adaptateur iSCSI en renseignant l'adresse de TrueNAS (`192.168.100.10`) et le port standard (`3260`). L'ESXi scanne ensuite automatiquement le réseau (Rescan) pour découvrir le disque LUN présenté par TrueNAS.

![](ressources/Capture%20d'écran%202026-06-22%20105228.png)

### Étape 15 : Création du Datastore VMFS
Lancement de l'assistant de création de nouvelle banque de données. L'ESXi reconnaît le "TrueNAS iSCSI Disk". Formatage complet du bloc avec le système de fichiers hautes performances **VMFS 6** sous le nom `ISCSI-DATASTORE`.

![](ressources/Capture%20d'écran%202026-06-22%20110359.png)

### Vue d'ensemble du Stockage ESXi
L'architecture hybride est fonctionnelle. L'hyperviseur dispose de deux banques de données réseau distinctes :
* Une banque de données orientée blocs : `ISCSI-DATASTORE` (VMFS6).
* Une banque de données orientée fichiers : `TRUENAS-NFS` (NFS).

![](ressources/Capture%20d'écran%202026-06-22%20114857.png)

---

## 4. Test d'Accès Client et Formatage via Windows (Démonstration)
Pour confirmer la parfaite diffusion de l'IQN iSCSI sur le réseau, le LUN a été monté et provisionné directement depuis la machine virtuelle d'administration Windows.

### Étape 16 : Connexion de l'Initiateur iSCSI
En utilisant l'outil natif "Initiateur iSCSI" de Windows et en ciblant l'IP `192.168.100.10`, le client a découvert et s'est connecté avec succès à la cible `iqn.2005-10.org.freenas.ctl:esxi-target`.

![](ressources/Capture%20d'écran%202026-06-22%20115808.png)

### Étape 17 : Initialisation dans le Gestionnaire de disques
Une fois la connexion iSCSI établie, le LUN est remonté au système d'exploitation. Dans le Gestionnaire de disques de Windows, le périphérique réseau apparaît initialement comme un disque dur physique de 32 Go non alloué.

![](ressources/Capture%20d'écran%202026-06-24%20133644.png)

### Étape 18 : Formatage NTFS et Attribution de lettre
Le disque a été mis en ligne, initialisé, puis formaté avec le système de fichiers Windows natif (NTFS). Une lettre de lecteur (E:) lui a été attribuée sous le nom de volume `ISCSI-DATASTORE`.

![](ressources/Capture%20d'écran%202026-06-24%20133713.png)

> **⚠️ Bilan Pédagogique Critique :** Cette action d'initialisation sous Windows a physiquement écrasé la table de partition et le système de fichiers VMFS précédemment créé par l'ESXi (Étape 15). Cela démontre concrètement l'absence de "Cluster Awareness" entre des systèmes d'exploitation isolés partageant un même LUN brut, entraînant la perte du Datastore côté hyperviseur.

### Étape 19 : Validation finale dans l'Explorateur
Le stockage SAN est désormais parfaitement reconnu par Windows et se comporte de manière totalement transparente, exactement comme un disque dur physique branché en local.

![](ressources/Capture%20d'écran%202026-06-24%20133733.png)