\# TP3 — Suite du TP2 : Inter-VLAN + Trunking avancé + ACL + DHCP



\## 0) Objectif du TP3



À partir du TP2 fonctionnel, l'objectif est d'améliorer le laboratoire :



\* Conserver le routage \*\*inter-VLAN\*\* (VLAN 10 / 20 / 99).

\* Améliorer le \*\*trunking\*\* avec une native VLAN dédiée.

\* Séparer la \*\*native VLAN\*\* de la VLAN management (bonne pratique).

\* Ajouter \*\*DHCP\*\* sur R1 pour distribuer les IP automatiquement (optionnel).

\* Ajouter une \*\*ACL\*\* pour empêcher le VLAN 10 d'accéder au réseau de management (VLAN 99).

\* Vérifier et dépanner avec les commandes Cisco appropriées.



---



\## 1) Topologie



La topologie reste identique au TP2 :



\* \*\*SW1 \& SW2\*\* : Commutateurs L2.

\* \*\*R1\*\* : Routeur (Router-on-a-Stick).

\* \*\*PC1 à PC4\*\* : VPCS.



\### Câblage



\* PC1 → SW1 e0/1 (VLAN 10)

\* PC2 → SW1 e0/2 (VLAN 20)

\* PC3 → SW2 e0/1 (VLAN 10)

\* PC4 → SW2 e0/2 (VLAN 20)

\* SW1 e0/0 ↔ SW2 e0/0 (TRUNK)

\* SW1 e0/3 ↔ R1 g0/0 (TRUNK)



---



\## 2) Plan d’adressage



Ajout du \*\*VLAN 999\*\* comme native VLAN dédiée (sécurité).



| VLAN | Nom | Réseau | Note |

| --- | --- | --- | --- |

| 10 | USERS | 192.168.10.0/24 |  |

| 20 | ADMIN | 192.168.20.0/24 |  |

| 99 | MGMT | 192.168.99.0/24 | Gestion |

| 999 | NATIVE | Aucun | Native / Blackhole |



\### Adressage Fixe (Si utilisé)



\* \*\*PC1 / PC3 (VLAN 10)\*\* : 192.168.10.10 \& .30 / GW : 192.168.10.1

\* \*\*PC2 / PC4 (VLAN 20)\*\* : 192.168.20.20 \& .40 / GW : 192.168.20.1

\* \*\*SW1 (VLAN 99)\*\* : 192.168.99.11 / GW : 192.168.99.1

\* \*\*SW2 (VLAN 99)\*\* : 192.168.99.12 / GW : 192.168.99.1



---



\## 3) Configuration SW1



```text

enable

conf t

hostname SW1

no ip domain-lookup



! VLANs

vlan 10

&nbsp;name USERS

vlan 20

&nbsp;name ADMIN

vlan 99

&nbsp;name MGMT

vlan 999

&nbsp;name NATIVE\_BLACKHOLE

exit



! Ports ACCESS

interface e0/1

&nbsp;description PC1\_VLAN10

&nbsp;switchport mode access

&nbsp;switchport access vlan 10

&nbsp;spanning-tree portfast

&nbsp;switchport port-security

&nbsp;switchport port-security maximum 2

&nbsp;switchport port-security violation restrict

&nbsp;switchport port-security mac-address sticky

exit



interface e0/2

&nbsp;description PC2\_VLAN20

&nbsp;switchport mode access

&nbsp;switchport access vlan 20

&nbsp;spanning-tree portfast

&nbsp;switchport port-security

&nbsp;switchport port-security maximum 2

&nbsp;switchport port-security violation restrict

&nbsp;switchport port-security mac-address sticky

exit



! Trunk vers SW2

interface e0/0

&nbsp;description TRUNK\_TO\_SW2

&nbsp;switchport trunk encapsulation dot1q

&nbsp;switchport mode trunk

&nbsp;switchport trunk allowed vlan 10,20,99,999

&nbsp;switchport trunk native vlan 999

&nbsp;switchport nonegotiate

exit



! Trunk vers R1

interface e0/3

&nbsp;description TRUNK\_TO\_R1

&nbsp;switchport trunk encapsulation dot1q

&nbsp;switchport mode trunk

&nbsp;switchport trunk allowed vlan 10,20,99,999

&nbsp;switchport trunk native vlan 999

&nbsp;switchport nonegotiate

exit



! SVI Management

interface vlan 99

&nbsp;ip address 192.168.99.11 255.255.255.0

&nbsp;no shutdown

exit



ip default-gateway 192.168.99.1

end

wr



```



---



\## 4) Configuration SW2



```text

enable

conf t

hostname SW2

no ip domain-lookup



vlan 10

&nbsp;name USERS

vlan 20

&nbsp;name ADMIN

vlan 99

&nbsp;name MGMT

vlan 999

&nbsp;name NATIVE\_BLACKHOLE

exit



interface e0/1

&nbsp;description PC3\_VLAN10

&nbsp;switchport mode access

&nbsp;switchport access vlan 10

&nbsp;spanning-tree portfast

exit



interface e0/2

&nbsp;description PC4\_VLAN20

&nbsp;switchport mode access

&nbsp;switchport access vlan 20

&nbsp;spanning-tree portfast

exit



interface e0/0

&nbsp;description TRUNK\_TO\_SW1

&nbsp;switchport trunk encapsulation dot1q

&nbsp;switchport mode trunk

&nbsp;switchport trunk allowed vlan 10,20,99,999

&nbsp;switchport trunk native vlan 999

&nbsp;switchport nonegotiate

exit



interface vlan 99

&nbsp;ip address 192.168.99.12 255.255.255.0

&nbsp;no shutdown

exit



ip default-gateway 192.168.99.1

end

wr



```



---



\## 5) Configuration R1 (Router-on-a-Stick + DHCP + ACL)



\### Configuration Interfaces et DHCP



```text

enable

conf t

hostname R1

no ip domain-lookup



interface g0/0

&nbsp;no shutdown

exit



! Sous-interfaces

interface g0/0.10

&nbsp;encapsulation dot1Q 10

&nbsp;ip address 192.168.10.1 255.255.255.0

exit



interface g0/0.20

&nbsp;encapsulation dot1Q 20

&nbsp;ip address 192.168.20.1 255.255.255.0

exit



interface g0/0.99

&nbsp;encapsulation dot1Q 99

&nbsp;ip address 192.168.99.1 255.255.255.0

exit



interface g0/0.999

&nbsp;encapsulation dot1Q 999 native

&nbsp;no ip address

exit



! Configuration DHCP

ip dhcp excluded-address 192.168.10.1 192.168.10.20

ip dhcp excluded-address 192.168.20.1 192.168.20.20

ip dhcp excluded-address 192.168.99.1 192.168.99.20



ip dhcp pool VLAN10\_USERS

&nbsp;network 192.168.10.0 255.255.255.0

&nbsp;default-router 192.168.10.1

&nbsp;dns-server 8.8.8.8

&nbsp;domain-name lab.local

exit



ip dhcp pool VLAN20\_ADMIN

&nbsp;network 192.168.20.0 255.255.255.0

&nbsp;default-router 192.168.20.1

&nbsp;dns-server 8.8.8.8

exit



```



\### Configuration ACL (Restriction VLAN 10)



```text

ip access-list extended VLAN10\_BLOCK\_MGMT

&nbsp;deny ip 192.168.10.0 0.0.0.255 192.168.99.0 0.0.0.255

&nbsp;permit ip 192.168.10.0 0.0.0.255 any

exit



interface g0/0.10

&nbsp;ip access-group VLAN10\_BLOCK\_MGMT in

exit

end

wr



```



---



\## 6) Configuration des VPCS



\* \*\*Option A (Statique)\*\* : `ip 192.168.10.10/24 192.168.10.1`

\* \*\*Option B (DHCP)\*\* : Taper `dhcp` puis vérifier avec `show ip`.



---



\## 7) Vérifications



\* \*\*VLANs\*\* : `show vlan brief`

\* \*\*Trunking\*\* : `show interfaces trunk`

\* \*\*SVI/Interfaces\*\* : `show ip interface brief`

\* \*\*ACL\*\* : `show access-lists`

\* \*\*DHCP\*\* : `show ip dhcp binding`



---



\## 8) Tests de connectivité attendus



1\. \*\*Même VLAN\*\* (PC1 → PC3) : \*\*OK\*\*

2\. \*\*Inter-VLAN\*\* (PC1 → PC2) : \*\*OK\*\*

3\. \*\*VLAN 10 vers Management\*\* (PC1 → 192.168.99.11) : \*\*Bloqué\*\* (ACL)

4\. \*\*VLAN 20 vers Management\*\* (PC2 → 192.168.99.11) : \*\*OK\*\*



---



\## 9) Dépannage



\* \*\*Ping Inter-VLAN échoue\*\* : Vérifier si `g0/0` sur R1 est `up`, vérifier l'encapsulation `dot1Q` et les `allowed vlan` sur les trunks.

\* \*\*VLAN 10 fonctionne mais pas le 20\*\* : Vérifier l'assignation des ports access et la sous-interface correspondante sur R1.

\* \*\*Native VLAN Mismatch\*\* : S'assurer que `switchport trunk native vlan 999` est configuré sur tous les ports trunks des deux côtés.



