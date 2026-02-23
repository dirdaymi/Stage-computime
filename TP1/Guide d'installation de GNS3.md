\#  Guide d'installation de GNS3



\##  Prérequis



Avant de commencer, assurez-vous que votre ordinateur répond aux exigences minimales :



\- \*\*Système d'exploitation\*\* : Windows (10/11, 64 bits recommandé), macOS ou Linux (Ubuntu/Debian recommandé)  

\- \*\*Processeur\*\* : Processeur multicœur avec virtualisation activée (Intel VT-x ou AMD-V — vérifiez dans le BIOS)  

\- \*\*RAM\*\* : Minimum 8 Go (\*\*16 Go recommandé\*\*)  

\- \*\*Espace disque\*\* : Minimum 10 Go d’espace libre  

\- \*\*Connexion Internet\*\* : Nécessaire pour télécharger GNS3 et ses dépendances  

\- \*\*Logiciels nécessaires\*\* : VirtualBox \*(optionnel si vous utilisez la GNS3 VM)\* et GNS3  



---



\##  Étape 1 : Téléchargement de GNS3



1\. Rendez-vous sur \[gns3.com](https://www.gns3.com)  

2\. Cliquez sur \*\*Download\*\* et créez un compte gratuit si nécessaire  

3\. Téléchargez la version correspondant à votre système (ex. : `GNS3-2.x.x.exe` pour Windows)  

4\. \*(Optionnel)\* Téléchargez la \*\*GNS3 VM\*\* (pour VirtualBox ou VMware) pour de meilleures performances  



---



\##  Étape 2 : Installation des prérequis



\###  Installez VirtualBox (facultatif)

1\. Téléchargez \*\*VirtualBox\*\* (gratuit) depuis \[virtualbox.org](https://www.virtualbox.org)  

2\. Suivez l’assistant d’installation par défaut  

3\. Vérifiez que la \*\*virtualisation (Intel VT-x ou AMD-V)\*\* est activée dans le BIOS  



\###  Installez Wireshark (facultatif)

1\. Téléchargez \*\*Wireshark\*\* depuis \[wireshark.org](https://www.wireshark.org)  

2\. Cochez \*\*Npcap\*\* lors de l’installation pour capturer les paquets réseau  



---



\##  Étape 3 : Installation de GNS3



1\. Lancez le fichier téléchargé (ex. : `GNS3-2.x.x.exe`)  

2\. Acceptez les termes de la licence  

3\. Sélectionnez les composants à installer :  

&nbsp;  -  \*\*VPCS\*\* (inclus dans GNS3)  

&nbsp;  -  \*\*Solar-PuTTY\*\* (pour la gestion des consoles)  

&nbsp;  -  Si Wireshark est déjà installé, décochez-le pour éviter un doublon  

4\. Choisissez le dossier d’installation par défaut (ex. : `C:\\Program Files\\GNS3` sous Windows)  

5\. Attendez la fin de l’installation  



---



\##  Étape 4 : Configuration de la GNS3 VM \*(facultatif mais recommandé)\*



\###  Importez la GNS3 VM

1\. Décompressez l’archive de la VM (ex. : `GNS3.VM.VirtualBox.2.x.x.zip`)  

2\. Ouvrez \*\*VirtualBox\*\*  

3\. Allez dans \*\*Fichier → Importer un appareil virtuel\*\*, puis sélectionnez le fichier `.ova`  

4\. Allouez au minimum :

&nbsp;  - \*\*4 Go de RAM\*\*  

&nbsp;  - \*\*2 cœurs CPU\*\*



\###  Démarrez la GNS3 VM

1\. Lancez la \*\*VM GNS3\*\* dans VirtualBox  

2\. Ensuite, ouvrez \*\*GNS3\*\* pour qu’il détecte automatiquement la VM  



---



&nbsp;\*\*Votre installation de GNS3 est maintenant terminée !\*\*  

Vous pouvez commencer à créer vos laboratoires de réseaux et tester vos topologies virtuelles 🎉



