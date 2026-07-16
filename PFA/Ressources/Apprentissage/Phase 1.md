# Phase 1 – Fondations L2 : Décryptage complet des commandes Cisco et choix d'architecture

> **Objectif pédagogique** : Comprendre *pourquoi* et *comment* chaque commande a été saisie, quelles autres options existaient, et en quoi les choix effectués servent la haute disponibilité et la sécurité du réseau.

---

## 1. Préparation de la session et environnement

```cisco
enable
configure terminal
```

| Commande | Rôle |
| :--- | :--- |
| `enable` | Passe en mode privilégié (exec) pour accéder aux commandes de configuration. |
| `configure terminal` | Passe en mode de configuration globale (`config#`). |

**Alternatives :** Il existe le mode `vlan database` (obsolète) pour créer des VLANs, mais `configure terminal` est la méthode moderne, robuste et intégrée au reste de la configuration.

---

## 2. Création des VLANs (Identique sur les 4 switchs)

```cisco
vlan 10
 name servers
! (… répétition pour 20, 30, 40, 50)
exit
```

### 2.1 Explication des commandes
- **`vlan 10`** : Crée l’ID du VLAN et entre en mode de configuration de ce VLAN. Si le VLAN existe déjà, on entre simplement dedans.
- **`name servers`** : Assigne un nom lisible à ce VLAN. Cela facilite le dépannage (lors d’un `show vlan brief`, le nom aide à identifier le rôle du VLAN sans devoir mémoriser les numéros).

### 2.2 Alternatives et justifications
- **Alternative au mode** : On pouvait encore utiliser le mode `vlan database` (mode ancien). **Pourquoi ce choix ?** Le mode `configure terminal` est la méthode standard actuelle, elle permet d’enchaîner les VLANs dans un seul bloc de configuration et évite de devoir sortir de la base de données.
- **Pourquoi ces numéros précis (10, 20, 30, 40, 50) ?** La segmentation répond à un besoin métier :
  - **10** : Serveurs (Web, ADDS, BDD, NAS)
  - **20** : Production
  - **30** : Sales (Vente)
  - **40** : Management (PC4, isolé des admins)
  - **50** : Admins (PC-Admin, PC-Admin2 – accès privilégié)
  Une numérotation non contiguë laisse des plages libres pour d’éventuelles extensions futures (ex. VLAN 60 pour les imprimantes).

---

## 3. Configuration des ports d’accès (Terminaux / Serveurs)

Exemple sur `Access-1` (port serveur) :
```cisco
interface e0/3
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 description "Lien vers Server-Web - VLAN10 Servers"
 no shutdown
```

### 3.1 Explication de chaque commande
| Commande | Rôle |
| :--- | :--- |
| `interface e0/3` | Sélectionne l’interface physique (ici `Ethernet0/3`) pour y appliquer une configuration. |
| `switchport mode access` | Force l’interface à être un **port d’accès** (trafic non tagué, destiné à un terminal). Contrairement à `dynamic auto` ou `dynamic desirable`, le port ne tentera **jamais** de négocier un trunk. C’est un choix de sécurité et de prédictibilité. |
| `switchport access vlan 10` | Assigne statiquement ce port au VLAN 10. Toute trame entrante non taguée sera automatiquement affectée au VLAN 10. |
| `spanning-tree portfast` | **Commande clé pour les terminaux** : elle désactive les états *Listening* et *Learning* du Spanning Tree sur ce port. Le port passe immédiatement en état *Forwarding* dès la mise sous tension du terminal. <br> **Pourquoi ?** Un serveur ou un PC qui démarre a besoin d’obtenir son IP via DHCP immédiatement. Sans `portfast`, il faudrait attendre 30 à 50 secondes (temps de convergence STP) avant que le port ne s’ouvre, ce qui est inacceptable pour une production. |
| `description "Lien vers Server-Web..."` | **Bonne pratique** : Ajoute un commentaire lisible indiquant le terminal connecté et son VLAN. Utile pour la maintenance future sans avoir à se reporter à la matrice de câblage à chaque intervention. |
| `no shutdown` | Active administrativement l’interface. Par défaut, les interfaces Cisco sont en état `shutdown` (down) après un démarrage. Cette commande garantit que le port est opérationnel dès la fin de la configuration. |

### 3.2 Alternatives et justifications
- **Alternative au `switchport mode access`** : `switchport mode dynamic desirable`. **Pourquoi l’avoir évité ?** Un port dynamique peut passer en mode trunk si le terminal connecté est lui-même configuré pour négocier un trunk (exemple : un autre switch). Cela créerait des failles de sécurité (un serveur pourrait théoriquement recevoir tous les VLANs). Le mode `access` explicite est donc une **mesure de durcissement**.
- **Alternative au `spanning-tree portfast`** : Ne pas le mettre. **Pourquoi ce choix ?** L’architecture est moderne et nécessite une mise à disposition instantanée des services. Le délai de convergence classique est pénalisant.
- **Alternative à `no shutdown`** : Laisser le port en état `shutdown` et l’activer manuellement plus tard. **Pourquoi ce choix ?** Dans un script de déploiement, tout doit être actif immédiatement pour les tests.

---

## 4. Configuration des ports Trunk (Liens inter-switchs)

Exemple sur `Distribution-1` (trunk vers Access-1) :
```cisco
interface e0/3
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 40
 switchport trunk allowed vlan 10,20,30,40,50
 description "Trunk principal vers Access-1"
 no shutdown
```

### 4.1 Explication de chaque commande
| Commande | Rôle |
| :--- | :--- |
| `switchport trunk encapsulation dot1q` | Définit le protocole d’encapsulation des trames sur le trunk. **802.1Q** est le standard IEEE qui insère un tag de 4 octets dans la trame Ethernet. |
| `switchport mode trunk` | Force le port à être un trunk **statique**. Le port ne négocie pas ; il est configuré en mode trunk permanent. |
| `switchport trunk native vlan 40` | Définit le **VLAN natif** (le seul VLAN dont les trames circulent **sans tag** sur le trunk). |
| `switchport trunk allowed vlan 10,20,30,40,50` | Filtre les VLANs autorisés à travers ce trunk. Seuls ces 5 VLANs pourront transiter. Tout autre VLAN (ex : VLAN 1, 99, 999) sera bloqué. |
| `description "Trunk principal..."` | Comme pour les ports d’accès, aide à l’identification lors d’un dépannage. |

### 4.2 Focus sécuritaire : le choix du Native VLAN
Pourquoi avoir modifié le Native VLAN (passé de 1 à 40) ? C’est une défense contre l’attaque de **VLAN Hopping par double tagging**.

> **Principe de l’attaque** : Un attaquant injecte une trame avec deux tags 802.1Q empilés. Le premier switch retire le tag du **Native VLAN** (s’il connaît ou devine ce VLAN). Le second tag, resté caché, est alors interprété par le switch suivant comme étant le VLAN cible (normalement inaccessible depuis le port de l’attaquant).  
> **Condition** : Cette attaque ne fonctionne que si l’attaquant connaît le Native VLAN. Or, par défaut, le VLAN 1 est le Native VLAN partout dans le monde. C’est donc la première hypothèse testée.

**Alternatives pour le Native VLAN :**
- **Option 1 – VLAN 1 par défaut** : Le plus simple, mais **très risqué**. C’est le choix qui a été évité.
- **Option 2 – VLAN inutilisé dédié (ex : VLAN 999)** : **Pratique recommandée** dans un environnement strict. On crée un VLAN vide, on ne l’utilise pour aucun trafic métier, et on le déclare comme Native VLAN. Cela rend l’attaque beaucoup plus difficile car l’attaquant ne peut pas deviner ce VLAN 999.
- **Option 3 – VLAN 40 (Management)** : **Choix pragmatique adopté par Computime**. Le VLAN 40 existe déjà et est utilisé par PC4. En le déclarant comme Native VLAN, on s’écarte du VLAN 1 par défaut.

> **💡 Nuance importante pour la soutenance** : Le choix du VLAN 40 est un **compromis** :
> - **Avantage** : On évite l’attaque par double tagging puisque le Native VLAN n’est plus le VLAN 1.
> - **Inconvénient** : Si un administrateur ou un protocole (comme CDP) envoie une trame non taguée par erreur sur un trunk, cette trame sera automatiquement affectée au VLAN 40 (Management) au lieu d’être bloquée ou envoyée dans un VLAN vide. Ce n’est pas critique, mais cela peut polluer le VLAN Management. La pratique ultra-sécurisée serait le VLAN 999 inutilisé.

### 4.3 Alternatives au mode trunk
- **Alternative** : `switchport mode dynamic desirable` ou `dynamic auto` + `switchport nonegotiate`. **Pourquoi éviter ?** La négociation DTP (Dynamic Trunking Protocol) est risquée : un attaquant pourrait forcer un port à devenir trunk et ainsi accéder à l’ensemble des VLANs. Le **mode trunk statique** est donc une **mesure de sécurité L2**.

### 4.4 Attention cruciale sur la cohérence du Native VLAN
> ⚠️ **Vérification obligatoire** : Les 5 liens trunk (Distribution-1, Distribution-2, Access-1↔Access-2) possèdent **10 extrémités** (2 par lien). Si un seul de ces ports omet la commande `switchport trunk native vlan 40`, le switch distant le détectera et enverra un message `%CDP-4-NATIVE_VLAN_MISMATCH`. Le trafic pourrait alors être mal interprété ou bloqué.

---

## 5. Spanning Tree Protocol (Rapid-PVST+)

### 5.1 Activation du mode Rapid-PVST+ sur les 4 switchs
```cisco
spanning-tree mode rapid-pvst
```

| Commande | Rôle |
| :--- | :--- |
| `spanning-tree mode rapid-pvst` | Active la version **Rapid Per-VLAN Spanning Tree Plus**. Cette version calcule une topologie STP *distincte* pour chaque VLAN et utilise le mécanisme RSTP (convergence rapide en 1 à 3 secondes, contre 30 à 50 secondes pour le PVST classique). |

**Alternatives :**
- **PVST classique** : Convergence lente (trop pénalisante pour un réseau redondant).
- **MST (Multiple Spanning Tree)** : Permet de grouper plusieurs VLANs dans des instances STP, réduisant la charge CPU. **Pourquoi Rapid-PVST+ ici ?** Dans cette topologie, nous avons seulement 5 VLANs. La charge CPU est donc négligeable, et Rapid-PVST+ reste plus simple à configurer et à dépanner qu’un MST avec ses mapings (nécessite une configuration des régions MST, des instances, etc.).

### 5.2 Répartition des priorités (Alignement avec VRRP)

```cisco
! Sur Distribution-1 (Root pour VLAN 10, 20, 50)
spanning-tree vlan 10,20,50 priority 4096
spanning-tree vlan 30,40 priority 8192

! Sur Distribution-2 (Root pour VLAN 30, 40)
spanning-tree vlan 30,40 priority 4096
spanning-tree vlan 10,20,50 priority 8192
```

| Commande | Rôle |
| :--- | :--- |
| `spanning-tree vlan X,Y priority 4096` | Force le switch à être **Root Bridge** pour les VLANs spécifiés. |
| `spanning-tree vlan X,Y priority 8192` | Force le switch à être **Root Bridge secondaire** (Backup) pour ces VLANs. |

**Comment fonctionne la priorité STP ?**
La priorité est une valeur de 0 à 65535 par multiple de 4096. Les valeurs valides sont : 0, 4096, 8192, 12288, …  
- **4096** est la plus petite valeur possible (hors 0), ce qui garantit l’élection du switch comme Root Bridge.  
- **8192** est la deuxième plus petite, faisant de ce switch le *Backup Root* (secondaire).

**Pourquoi cette répartition précise (10/20/50 vs 30/40) ?**
Cette répartition **anticipe la Phase 2** où VRRP sera configuré :
- **Distribution-1** sera le **Master VRRP** pour les VLANs 10, 20, 50. Le trafic L3 sortant vers ces VLANs passera donc par Distribution-1.
- **Distribution-2** sera le **Master VRRP** pour les VLANs 30, 40. Le trafic L3 sortant vers ces VLANs passera donc par Distribution-2.

> **💡 Problème du "Trombone Routing"** :  
> Si le Root STP était Distribution-2 pour le VLAN 10, mais que le Master VRRP était Distribution-1, une trame venant de PC1 (VLAN 20) vers un serveur (VLAN 10) emprunterait le chemin L2 optimal vers Distribution-2 (Root), mais celle-ci n’ayant pas de route active (car VRRP est sur Distribution-1), elle devrait renvoyer la trame à Distribution-1 pour être routée. Cela crée un détour appelé *trombone*.
> **La solution** : Aligner Root STP et Master VRRP sur le même switch pour chaque VLAN. C’est exactement ce qui est fait ici.

---

## 6. Commandes de vérification (Show commands)

### 6.1 Vérifier l’existence et l’affectation des VLANs
```cisco
do show vlan brief
```
> **Astuce** : Le préfixe `do` permet d’exécuter une commande de niveau privilégié (`#`) sans sortir du mode de configuration globale.

**Ce qu’il faut regarder :**
- Les VLANs 10 à 50 apparaissent bien avec le bon statut `active`.
- Les ports assignés (ex : `Et0/3`, `Et1/0` sur `Access-1`) correspondent exactement à la matrice de câblage.

### 6.2 Vérifier la cohérence des Trunks et du Native VLAN
```cisco
show interfaces trunk
```
**Ce qu’il faut regarder :**
- `Port` : Doit lister uniquement les ports configurés en trunk (ex : `Et0/0`, `Et0/1`, `Et0/2` sur `Access-1`). *Si un port serveur apparaît, c’est une erreur.*
- `Native vlan` : Doit être `40` sur **toutes** les extrémités de tous les trunks.
- `Vlans allowed on trunk` : Doit être `10,20,30,40,50` sur tous les trunks. Si un seul VLAN manque, le trafic de ce VLAN ne passera pas.

### 6.3 Vérifier les rôles STP (Root / Backup)
```cisco
show spanning-tree vlan 50
show spanning-tree vlan 40
```

**Ce qu’il faut regarder :**
- Pour le VLAN 50 (exécuté sur `Distribution-1`) : `This bridge is the root` – confirme que la priorité 4096 a bien été élue.
- Pour le VLAN 40 (exécuté sur `Distribution-2`) : `This bridge is the root` – confirme la bascule.
- Si on exécute `show spanning-tree vlan 40` sur `Distribution-1`, il doit afficher `Root ID` avec l’adresse MAC de `Distribution-2` (confirmant qu’il est en état *Backup*).

---

## 7. Conclusion de la Phase 1

Cette phase a posé **les fondations L2 sécurisées et redondantes** de l’infrastructure Computime :

1. **Segmentation logique** par 5 VLANs métiers distincts.
2. **Durcissement des Trunks** contre le VLAN Hopping (Native VLAN 40).
3. **Redondance L2** via Rapid-PVST+ avec un alignement mathématique des priorités STP sur la future répartition VRRP (évitant le trombone).
4. **Convergence rapide** grâce à `portfast` sur les terminaux et `rapid-pvst` sur l’ensemble, garantissant une reprise quasi-instantanée après une rupture de lien.

> **Prochaines étapes** : La Phase 2 prendra le relais sur les interfaces L3 restées en attente (`Ethernet0/0`, `0/1`, `0/2` de Distribution-1/2) pour activer **OSPF**, **VRRP** (la répartition promulguée ici) et les **ACLs** de filtrage inter-VLANs.