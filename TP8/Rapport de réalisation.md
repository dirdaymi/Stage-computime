# Rapport de Laboratoire : Architecture VMware ESXi, TrueNAS et Windows

## 1. Architecture et Topologie du LAB
Ce laboratoire vise à mettre en place une infrastructure virtualisée complète intégrant un hyperviseur, un système de stockage partagé et une machine cliente, le tout isolé sur un réseau privé virtuel.

* **Réseau :** VMnet2 (Host-Only) - `192.168.100.0/24`
* **Hyperviseur ESXi 7 :** `192.168.100.100`
* **Stockage NAS (TrueNAS) :** `192.168.100.10`
* **Client d'administration (Windows) :** `192.168.100.2`

---

## 2. Déploiement de l'Hyperviseur (ESXi 7)

### Étape 3 : Installation de la VM ESXi
Amorçage de la machine virtuelle sur l'ISO ESXi 7. Chargement et décompression des modules du VMkernel.

![](captures/Capture%20d'écran%202026-06-18%20105453.png)

### Étape 4 : Configuration réseau (Management Network)
Après l'installation, accès à la console locale (DCUI) pour paramétrer la carte réseau principale.

![](captures/Capture%20d'écran%202026-06-18%20112747.png)

Désactivation du DHCP et attribution de la configuration IPv4 statique requise pour l'administration :
* **IP :** `192.168.100.100`
* **Masque :** `255.255.255.0`

![](captures/Capture%20d'écran%202026-06-18%20112949.png)

### Étape 5 : Validation de l'accès à ESXi
Test de connectivité ICMP (Ping) depuis l'hôte physique vers l'hyperviseur pour valider le routage sur le sous-réseau `VMnet2`.

![](captures/Capture%20d'écran%202026-06-18%20121045.png)

Connexion réussie au vSphere Host Client via le navigateur. Le tableau de bord indique que l'hyperviseur est fonctionnel, en attente de la configuration d'une banque de données.

![](captures/Capture%20d'écran%202026-06-18%20112630.png)
![](captures/Capture%20d'écran%202026-06-18%20121201.png)

---

## 3. Déploiement du Serveur de Stockage (TrueNAS)

### Étape 7 : Configuration IP de TrueNAS
Post-installation de TrueNAS, configuration de l'interface réseau via la console système pour lui attribuer l'IP `192.168.100.10`.

![](captures/Capture%20d'écran%202026-06-18%20123812.png)

### Étape 8 : Accès à l'interface d'administration
Connexion au Dashboard Web de TrueNAS. Le système est opérationnel.

![](captures/Capture%20d'écran%202026-06-18%20124725.png)

### Étape 9 : Configuration du stockage (Pool & Dataset)
Création du Pool de stockage ZFS (`POOL_LAB`). Pour ce laboratoire à disque unique, la topologie "Stripe" (Bande) a été utilisée.

![](captures/Capture%20d'écran%202026-06-19%20110922.png)

Création d'un jeu de données (Dataset) nommé `dataset_lab` au sein du Pool pour isoler proprement le partage réseau.

![](captures/Capture%20d'écran%202026-06-19%20112109.png)

### Étape 10 : Configuration du protocole NFS
Activation du démon NFS dans le menu **Services** et configuration en "Auto Start".

![](captures/Capture%20d'écran%202026-06-19%20112121.png)

Création du partage Unix (NFS) pointant vers l'arborescence : `/mnt/POOL_LAB/dataset_lab`.

![](captures/Capture%20d'écran%202026-06-19%20112059.png)

---

## 4. Déploiement de la VM d'administration Windows

### Étapes 11 & 12 : Installation et Configuration réseau
Déploiement de la machine virtuelle Windows et configuration de la carte réseau avec l'adresse IP `192.168.100.2`.

![](captures/Capture%20d'écran%202026-06-19%20112636.png)

### Étape 13 : Vérification de la topologie réseau
Validation de la communication avec tous les nœuds de l'infrastructure :

**Connectivité vers le stockage TrueNAS (192.168.100.10) : OK**
![](captures/Capture%20d'écran%202026-06-19%20112652.png)

**Connectivité vers l'hyperviseur ESXi (192.168.100.100) : OK**
![](captures/Capture%20d'écran%202026-06-19%20112705.png)

---

## 5. Intégration Finale : Montage du Datastore

### Étape 14 : Ajouter TrueNAS comme Datastore ESXi
Configuration dans l'ESXi de la nouvelle banque de données réseau (NFS v3) avec les paramètres de TrueNAS.

![](captures/Capture%20d'écran%202026-06-19%20112917.png)

> **⚠️ Problème rencontré : "The NFS server denied the mount request"**
> Lors des tentatives de montage, l'ESXi a renvoyé une erreur car TrueNAS bloquait la connexion par mesure de sécurité.
> 
> **Résolution (Troubleshooting) :** > Retour sur TrueNAS pour éditer le partage NFS. Dans les options avancées du partage, les accès ont été explicitement restreints et autorisés pour :
> * **Le réseau global :** `192.168.100.0/24`
> * **L'hôte spécifique (ESXi) :** `192.168.100.100`

![](captures/Capture%20d'écran%202026-06-19%20115039.png)

**Résultat final :** Suite à la correction des autorisations réseau, la création du Datastore s'est terminée avec succès. La banque de données `TRUENAS-NFS` (61,04 Go) est montée en lecture/écriture sur l'hyperviseur.

![](captures/Capture%20d'écran%202026-06-19%20113841.png)

---

## 6. Étape Supplémentaire : Accès Client via SMB (Windows)
Afin de rendre le même espace de stockage accessible directement depuis l'explorateur de fichiers de la machine d'administration Windows, le protocole SMB a été configuré en parallèle du NFS.

**Activation du service SMB** dans TrueNAS avec démarrage automatique :
![](captures/Capture%20d'écran%202026-06-19%20120039.png)

**Création du partage Windows (SMB)** pointant vers le même Dataset (`/mnt/POOL_LAB/dataset_lab`) :
![](captures/Capture%20d'écran%202026-06-19%20120003.png)

Le Dataset affiche désormais clairement qu'il est partagé via les deux protocoles simultanément (icônes SMB et NFS actives) :
![](captures/Capture%20d'écran%202026-06-19%20120059.png)

**Validation de l'accès :** Depuis la machine virtuelle Windows, un accès via le chemin réseau `\\192.168.100.10` permet de visualiser et de modifier le contenu du dossier `dataset_lab` de manière transparente.
![](captures/Capture%20d'écran%202026-06-19%20115936.png)

---
**Conclusion :** L'objectif du laboratoire est pleinement atteint. L'ESXi dispose d'un espace de stockage réseau sécurisé (NFS) pour héberger ses futures VMs, et ce même espace est gérable depuis un client Windows (SMB).