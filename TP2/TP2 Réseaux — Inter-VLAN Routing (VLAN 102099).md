\## 0) Objectif du TP



L'objectif est de mettre en place des VLANs sur deux commutateurs Cisco (L2) et d'utiliser un "Router-on-a-Stick" pour permettre le routage inter-VLAN.



\* \*\*VLAN 10 :\*\* USERS (192.168.10.0/24)

\* \*\*VLAN 20 :\*\* ADMIN (192.168.20.0/24)

\* \*\*VLAN 99 :\*\* MGMT (Management switches) (192.168.99.0/24)

\* \*\*Trunk 1 :\*\* Entre SW1 et SW2

\* \*\*Trunk 2 :\*\* Entre SW1 et R1 (Router-on-a-Stick)



\## 1) Matériel GNS3 (Topologie)



Ajoutez les éléments suivants dans votre espace de travail GNS3 :



\* 2 × Switch Cisco IOSvL2 (ou IOU L2).

\* 1 × Routeur Cisco IOSv (ou c3725/7200).

\* 4 × VPCS (PC1, PC2, PC3, PC4).



\### Câblage



\* \*\*PC1\*\* vers \*\*SW1\*\* (e0/1) - VLAN 10

\* \*\*PC2\*\* vers \*\*SW1\*\* (e0/2) - VLAN 20

\* \*\*PC3\*\* vers \*\*SW2\*\* (e0/1) - VLAN 10

\* \*\*PC4\*\* vers \*\*SW2\*\* (e0/2) - VLAN 20

\* \*\*SW1\*\* (e0/0) vers \*\*SW2\*\* (e0/0) - TRUNK

\* \*\*R1\*\* (g0/0) vers \*\*SW1\*\* (e0/3) - TRUNK vers routeur



\*Note : Les noms d'interfaces peuvent varier (e0/x ou g0/x) selon vos images IOS. Adaptez les commandes en conséquence.\*



\## 2) Plan d’adressage



\### PCs (VPCS)



| Machine | VLAN | Adresse IP | Passerelle (GW) |

| --- | --- | --- | --- |

| PC1 | 10 | 192.168.10.10/24 | 192.168.10.1 |

| PC3 | 10 | 192.168.10.30/24 | 192.168.10.1 |

| PC2 | 20 | 192.168.20.20/24 | 192.168.20.1 |

| PC4 | 20 | 192.168.20.40/24 | 192.168.20.1 |



\### Management (SVI VLAN 99)



\* \*\*SW1 :\*\* 192.168.99.11/24 (GW: 192.168.99.1)

\* \*\*SW2 :\*\* 192.168.99.12/24 (GW: 192.168.99.1)



\### Routeur (Sous-interfaces sur g0/0)



\* \*\*g0/0.10 :\*\* 192.168.10.1/24

\* \*\*g0/0.20 :\*\* 192.168.20.1/24

\* \*\*g0/0.99 :\*\* 192.168.99.1/24



---



\## 3) Configuration SW1



```cisco

enable

conf t

hostname SW1

no ip domain-lookup



! 1) Creation VLANs

vlan 10

&nbsp;name USERS

vlan 20

&nbsp;name ADMIN

vlan 99

&nbsp;name MGMT

exit



! 2) Ports ACCESS pour PCs

interface e0/1

&nbsp;switchport mode access

&nbsp;switchport access vlan 10

&nbsp;spanning-tree portfast

exit



interface e0/2

&nbsp;switchport mode access

&nbsp;switchport access vlan 20

&nbsp;spanning-tree portfast

exit



! 3) Trunk vers SW2

interface e0/0

&nbsp;switchport trunk encapsulation dot1q

&nbsp;switchport mode trunk

&nbsp;switchport trunk allowed vlan 10,20,99

&nbsp;switchport trunk native vlan 99

exit



! 4) Trunk vers routeur

interface e0/3

&nbsp;switchport trunk encapsulation dot1q

&nbsp;switchport mode trunk

&nbsp;switchport trunk allowed vlan 10,20,99

&nbsp;switchport trunk native vlan 99

exit



! 5) Management SVI VLAN 99

interface vlan 99

&nbsp;ip address 192.168.99.11 255.255.255.0

&nbsp;no shutdown

exit



! 6) Default gateway du switch

ip default-gateway 192.168.99.1

end

wr



```



\*Note : Si la commande `switchport trunk encapsulation dot1q` n'est pas supportée, passez directement à `switchport mode trunk`.\*



---



\## 4) Configuration SW2



```cisco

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

exit



interface e0/1

&nbsp;switchport mode access

&nbsp;switchport access vlan 10

&nbsp;spanning-tree portfast

exit



interface e0/2

&nbsp;switchport mode access

&nbsp;switchport access vlan 20

&nbsp;spanning-tree portfast

exit



! Trunk vers SW1

interface e0/0

&nbsp;switchport trunk encapsulation dot1q

&nbsp;switchport mode trunk

&nbsp;switchport trunk allowed vlan 10,20,99

&nbsp;switchport trunk native vlan 99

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



\## 5) Configuration Routeur R1 (Router-on-a-stick)



```cisco

enable

conf t

hostname R1

no ip domain-lookup



interface g0/0

&nbsp;no shutdown

exit



! VLAN 10

interface g0/0.10

&nbsp;encapsulation dot1Q 10

&nbsp;ip address 192.168.10.1 255.255.255.0

exit



! VLAN 20

interface g0/0.20

&nbsp;encapsulation dot1Q 20

&nbsp;ip address 192.168.20.1 255.255.255.0

exit



! VLAN 99 (native)

interface g0/0.99

&nbsp;encapsulation dot1Q 99 native

&nbsp;ip address 192.168.99.1 255.255.255.0

exit



end

wr



```



---



\## 6) Configuration IP sur VPCS



Saisissez ces commandes dans la console de chaque PC :



\* \*\*PC1 :\*\* `ip 192.168.10.10/24 192.168.10.1`

\* \*\*PC3 :\*\* `ip 192.168.10.30/24 192.168.10.1`

\* \*\*PC2 :\*\* `ip 192.168.20.20/24 192.168.20.1`

\* \*\*PC4 :\*\* `ip 192.168.20.40/24 192.168.20.1`



---



\## 7) Vérification



Utilisez ces commandes pour valider votre configuration :



\* \*\*Vérifier les VLANs :\*\* `show vlan brief`

\* \*\*Vérifier les Trunks :\*\* `show interfaces trunk` ou `show interfaces \[interface] switchport`

\* \*\*Vérifier les interfaces IP :\*\* `show ip interface brief`



---



\## 8) Tests de connectivité



1\. \*\*Même VLAN :\*\* PC1 doit pouvoir pinger PC3 (`ping 192.168.10.30`).

2\. \*\*Inter-VLAN :\*\* PC1 doit pouvoir pinger PC2 (`ping 192.168.20.20`).

3\. \*\*Management :\*\* SW1 doit pouvoir pinger l'interface de management du routeur R1 (`ping 192.168.99.1`).





