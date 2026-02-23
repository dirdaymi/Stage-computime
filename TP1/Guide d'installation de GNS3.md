\# Guide d'installation de GNS3



Ce document décrit les étapes nécessaires pour installer et configurer GNS3 sur votre système.



\## Prérequis



Avant de commencer, assurez-vous que votre ordinateur répond aux exigences minimales suivantes :



| Composant | Spécifications |

| --- | --- |

| \*\*Système d'exploitation\*\* | Windows (10/11, 64 bits), macOS, ou Linux (Ubuntu/Debian) |

| \*\*Processeur\*\* | Multicœur avec virtualisation activée (Intel VT-x ou AMD-V) |

| \*\*RAM\*\* | 8 Go minimum (16 Go recommandé) |

| \*\*Espace disque\*\* | 10 Go d'espace libre minimum |

| \*\*Connexion\*\* | Internet requis pour le téléchargement des composants |



\### Logiciels nécessaires



\* \*\*GNS3\*\* (logiciel principal)

\* \*\*VirtualBox\*\* (optionnel, requis pour l'utilisation de la GNS3 VM)



---



\## Étape 1 : Téléchargement de GNS3



1\. Rendez-vous sur le site officiel : \[gns3.com](https://www.gns3.com).

2\. Cliquez sur le bouton \*\*Download\*\* et créez un compte gratuit si nécessaire.

3\. Téléchargez la version correspondant à votre système d'exploitation.

4\. \*\*Optionnel :\*\* Téléchargez la \*\*GNS3 VM\*\* (pour VirtualBox ou VMware) afin de bénéficier de meilleures performances et d'une plus grande stabilité.



---



\## Étape 2 : Installation des prérequis



\### VirtualBox (facultatif)



1\. Téléchargez VirtualBox sur \[virtualbox.org](https://www.virtualbox.org).

2\. Suivez l'assistant d'installation en conservant les options par défaut.

3\. \*\*Important :\*\* Vérifiez que la virtualisation est bien activée dans le BIOS de votre machine.



\### Wireshark (facultatif)



1\. Téléchargez Wireshark sur \[wireshark.org](https://www.wireshark.org).

2\. Lors de l'installation, veillez à cocher la case \*\*Npcap\*\* pour permettre la capture des paquets réseau.



---



\## Étape 3 : Installation de GNS3



1\. Lancez l'exécutable téléchargé (ex. : `GNS3-2.x.x.exe`).

2\. Acceptez les termes de la licence.

3\. \*\*Sélection des composants :\*\*

\* Cochez \*\*VPCS\*\*.

\* Cochez \*\*Solar-PuTTY\*\* pour la gestion des consoles.

\* Si Wireshark est déjà présent sur votre système, décochez-le pour éviter les doublons.





4\. Finalisez l'installation en choisissant le dossier de destination par défaut.



---



\## Étape 4 : Configuration de la GNS3 VM (recommandé)



1\. \*\*Importation :\*\* Décompressez l'archive de la GNS3 VM.

2\. Dans VirtualBox, allez dans \*\*Fichier > Importer un appareil virtuel\*\* et sélectionnez le fichier `.ova`.

3\. \*\*Ressources :\*\* Allouez un minimum de \*\*4 Go de RAM\*\* et \*\*2 cœurs CPU\*\* à cette machine virtuelle.

4\. \*\*Lancement :\*\* Démarrez la GNS3 VM dans VirtualBox avant d'ouvrir l'application GNS3.





