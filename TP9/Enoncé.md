## Architecture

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

# Objectif

Créer :

- ESXi 7
    
- TrueNAS
    
- Stockage iSCSI
    
- Datastore VMFS sur ESXi
    
- VM Windows
    

Résultat :

```text
TrueNAS
    ↓ iSCSI
ESXi
    ↓ VMFS Datastore
Windows VM
```

---

# Étape 1 : Installer ESXi

Même procédure que précédemment.

IP :

```text
192.168.100.100
```

---

# Étape 2 : Installer TrueNAS

Même procédure.

IP :

```text
192.168.100.10
```

---

# Étape 3 : Créer un Pool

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
100 GB
```

Créer.

---

# Étape 4 : Créer un ZVOL iSCSI

Dans TrueNAS :

```text
Storage
 └── Pools
      └── POOL-LAB
           └── Add Zvol
```

Nom :

```text
ESXI-DATASTORE
```

Taille :

```text
80 GB
```

Créer.

---

# Étape 5 : Activer le service iSCSI

Dans :

```text
Services
```

Activer :

```text
iSCSI
```

Puis :

```text
Start
Auto Start
```

---

# Étape 6 : Créer le Portal

```text
Sharing
 └── Block Shares (iSCSI)
      └── Portals
```

Créer :

```text
Portal Name:
Portal1
```

IP :

```text
0.0.0.0
```

ou

```text
192.168.100.10
```

---

# Étape 7 : Créer l'Initiator

```text
Initiators
```

Créer :

```text
ALL
```

Autoriser :

```text
ALL
```

---

# Étape 8 : Créer la Target

```text
Targets
 └── Add
```

Nom :

```text
esxi-target
```

IQN :

```text
iqn.2026-06.lab:esxi-target
```

Portal :

```text
Portal1
```

Initiator :

```text
ALL
```

---

# Étape 9 : Créer l'Extent

```text
Extents
 └── Add
```

Nom :

```text
extent-esxi
```

Type :

```text
Device
```

Choisir :

```text
ESXI-DATASTORE
```

---

# Étape 10 : Associer Target et Extent

```text
Associated Targets
 └── Add
```

Target :

```text
esxi-target
```

Extent :

```text
extent-esxi
```

Enregistrer.

---

# Étape 11 : Vérifier iSCSI

Depuis ESXi :

```text
ping 192.168.100.10
```

Doit répondre.

---

# Étape 12 : Ajouter l'adaptateur iSCSI sur ESXi

Interface Web ESXi :

```text
Storage
 └── Adapters
```

Ajouter :

```text
Software iSCSI Adapter
```

Activer.

---

# Étape 13 : Configurer Dynamic Discovery

Dans :

```text
Storage
 └── Adapters
      └── iSCSI
           └── Dynamic Discovery
```

Ajouter :

```text
192.168.100.10
```

Port :

```text
3260
```

Sauvegarder.

---

# Étape 14 : Rescan

```text
Storage
 └── Adapters
      └── Rescan
```

ESXi doit détecter :

```text
ESXI-DATASTORE
```

---

# Étape 15 : Créer un Datastore VMFS

```text
Storage
 └── Datastores
      └── New Datastore
```

Choisir :

```text
VMFS
```

Nom :

```text
ISCSI-DATASTORE
```

Disque :

```text
ESXI-DATASTORE
```

Finish.

---

# Étape 16 : Vérification

Vous devez voir :

```text
Storage
 └── ISCSI-DATASTORE
```

Capacité :

```text
80 GB
```

---

# Étape 17 : Créer Windows Server

Même procédure.

Configuration :

```text
CPU : 2 vCPU
RAM : 4 GB
Disk : 60 GB
Network : VMnet2
```

IP :

```text
192.168.100.2
```

---

# Étape 18 : Tests

Depuis Windows :

```cmd
ping 192.168.100.100
ping 192.168.100.10
```

Depuis ESXi :

```text
Storage visible
Datastore VMFS visible
```

---

# Résultat final

__

|Machine|IP|
|---|---|
|ESXi 7|192.168.100.100|
|TrueNAS|192.168.100.10|
|Windows|192.168.100.2|

---

# Ce que le stagiaire apprend

### Partie 1 : Virtualisation

- Installation ESXi
    
- vSphere Host Client
    
- Création VM
    
- Réseau VMware
    

### Partie 2 : Stockage SAN

- Concepts SAN
    
- LUN
    
- Target
    
- Initiator
    
- IQN
    
- VMFS
    

### Partie 3 : TrueNAS

- Pool ZFS
    
- ZVOL
    
- Services iSCSI
    

### Partie 4 : VMware Storage

- Software iSCSI Adapter
    
- Dynamic Discovery
    
- Rescan
    
- Datastore VMFS
    

### Progression recommandée

```text
LAB 1 → ESXi + TrueNAS + iSCSI
LAB 2 → ESXi + TrueNAS + NFS
LAB 3 → ESXi + VLANs
LAB 4 → ESXi + pfSense
LAB 5 → ESXi + Windows AD/DNS/DHCP
LAB 6 → ESXi + vCenter
LAB 7 → ESXi + HA + vMotion
```

C'est exactement la progression utilisée dans beaucoup de formations VMware et d'environnements d'entreprise avant d'aborder vCenter, les clusters et les infrastructures de production.