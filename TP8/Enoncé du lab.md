## Architecture du LAB

```text
                    Réseau VMnet2 (Host-Only)
                    192.168.100.0/24

+--------------------------------------------------+
|              VMware Workstation                  |
|                                                  |
|  ESXi-7           192.168.100.100               |
|  TrueNAS          192.168.100.10                |
|  Windows Server   192.168.100.2                 |
|                                                  |
+--------------------------------------------------+
```

---

# Étape 1 : Télécharger les ISO

### ESXi 7

Télécharger l'ISO ESXi 7 :

[VMware ESXi 7 Archive](https://archive.org/details/vmware-esxi-7?utm_source=chatgpt.com "https://archive.org/details/vmware-esxi-7?utm_source=chatgpt.com")

### TrueNAS

Télécharger TrueNAS Core :

[TrueNAS Download](https://www.truenas.com/freenas/?utm_source=chatgpt.com "https://www.truenas.com/freenas/?utm_source=chatgpt.com")

### Windows

Télécharger Windows Server 2022 ou Windows 10/11 :

[Microsoft Evaluation Center](https://www.microsoft.com/evalcenter/?utm_source=chatgpt.com "https://www.microsoft.com/evalcenter/?utm_source=chatgpt.com")

---

# Étape 2 : Créer le réseau VMnet2

Dans VMware Workstation :

```text
Edit
 └── Virtual Network Editor
```

Créer :

```text
VMnet2
Type : Host-Only

Subnet IP :
192.168.100.0

Mask :
255.255.255.0

DHCP :
Disabled
```

Appliquer.

---

# Étape 3 : Créer la VM ESXi

## Nouvelle VM

```text
File
 └── New Virtual Machine
```

### Paramètres

```text
Name :
ESXi7

Guest OS :
VMware ESXi 7

CPU :
4 vCPU

RAM :
8 GB

Disk :
100 GB

Network :
VMnet2
```

Monter l'ISO ESXi 7.

---

## Installation ESXi

Boot sur ISO.

Suivre :

```text
Enter
F11
Accept EULA
```

Choisir disque :

```text
100 GB
```

Mot de passe :

```text
root
VMware@123
```

Installation terminée :

```text
Reboot
```

---

# Étape 4 : Configurer IP ESXi

Après démarrage :

```text
F2
```

Login :

```text
root
VMware@123
```

### Configure Management Network

```text
IPv4 Configuration
```

Choisir :

```text
Set static IPv4
```

Adresse :

```text
IP       : 192.168.100.100
Mask     : 255.255.255.0
Gateway  : 192.168.100.1
```

DNS :

```text
8.8.8.8
```

Valider :

```text
ESC
Y
```

---

# Étape 5 : Tester ESXi

Depuis votre PC :

```bash
ping 192.168.100.100
```

Accès Web :

```text
https://192.168.100.100
```

Connectez-vous :

```text
User : root
Pass : VMware@123
```

---

# Étape 6 : Créer la VM TrueNAS

## Nouvelle VM

```text
Name :
TrueNAS

Guest :
FreeBSD 13 x64

CPU :
2 vCPU

RAM :
8 GB

Disk 1 :
32 GB (OS)

Disk 2 :
100 GB (Data)

Network :
VMnet2
```

Monter ISO TrueNAS.

---

## Installation

Choisir :

```text
Install/Upgrade
```

Sélectionner :

```text
Disk 32 GB
```

Mot de passe :

```text
admin123
```

Installation terminée :

```text
Reboot
```

---

# Étape 7 : Configurer IP TrueNAS

Console :

```text
1) Configure Network Interfaces
```

Adresse :

```text
192.168.100.10
```

Masque :

```text
24
```

Gateway :

```text
192.168.100.1
```

---

# Étape 8 : Accéder à TrueNAS

Depuis navigateur :

```text
http://192.168.100.10
```

ou

```text
https://192.168.100.10
```

Connexion :

```text
User : root
Pass : admin123
```

---

# Étape 9 : Créer un Pool de stockage

Dans TrueNAS :

```text
Storage
 └── Pools
      └── Create Pool
```

Nom :

```text
POOL-LAB
```

Ajouter :

```text
Disk 100 GB
```

Créer.

---

# Étape 10 : Activer NFS

```text
Sharing
 └── Unix Shares (NFS)
```

Créer :

```text
/path :
/mnt/POOL-LAB
```

Puis :

```text
Services
 └── NFS
       Start
       Auto Start
```

---

# Étape 11 : Créer Windows VM

Nouvelle VM :

```text
Name :
Windows

CPU :
2 vCPU

RAM :
4 GB

Disk :
60 GB

Network :
VMnet2
```

Monter ISO Windows.

Installer normalement.

---

# Étape 12 : Configurer IP Windows

```text
IP      : 192.168.100.2
Mask    : 255.255.255.0
Gateway : 192.168.100.1
DNS     : 8.8.8.8
```

Commande :

```cmd
ipconfig
```

Résultat attendu :

```text
IPv4 Address . . . . . : 192.168.100.2
Subnet Mask  . . . . . : 255.255.255.0
```

---

# Étape 13 : Vérification réseau

Depuis Windows :

```cmd
ping 192.168.100.100
```

Réponse :

```text
Reply from 192.168.100.100
```

Puis :

```cmd
ping 192.168.100.10
```

Réponse :

```text
Reply from 192.168.100.10
```

---

# Étape 14 : Ajouter TrueNAS comme Datastore ESXi (NFS)

Dans ESXi :

```text
Storage
 └── New Datastore
```

Choisir :

```text
NFS
```

Paramètres :

```text
Name :
TRUENAS-NFS

Server :
192.168.100.10

Folder :
/mnt/POOL-LAB
```

Finish.

---

# Résultat final

__

|Machine|IP|
|---|---|
|ESXi 7|192.168.100.100|
|TrueNAS|192.168.100.10|
|Windows|192.168.100.2|

Tests :

```bash
ping 192.168.100.100
ping 192.168.100.10
ping 192.168.100.2
```

Objectif final :

```text
✓ ESXi installé
✓ TrueNAS installé
✓ Pool créé
✓ NFS partagé
✓ Datastore NFS monté sur ESXi
✓ Windows accessible
✓ Tout le LAB sur 192.168.100.0/24
```

Ce LAB est suffisant pour apprendre :

- VMware ESXi
    
- vSphere Host Client
    
- Datastore NFS
    
- TrueNAS
    
- Stockage partagé
    
- Administration système et virtualisation.