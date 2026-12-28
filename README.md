# Stage-computime

Ce dépôt rassemble l'ensemble de mes travaux réalisés pendant mon stage en alternance chez **Computime Sarl** : travaux pratiques réseau et système, projet de fin d'année (PFA), projet entreprise et projet final.

## Sommaire

| Dossier | Sujet | Contenu principal |
|---|---|---|
| [TP1](TP1/) | Installation de GNS3 | [Guide d'installation de GNS3](TP1/Guide%20d'installation%20de%20GNS3.md) |
| [TP2](TP2/) | Routage inter-VLAN | [TP2 Réseaux — Inter-VLAN Routing](TP2/TP2%20R%C3%A9seaux%20%E2%80%94%20Inter-VLAN%20Routing%20%28VLAN%20102099%29.md) |
| [TP3](TP3/) | Inter-VLAN, trunking, ACL, DHCP | [README TP3](TP3/README.md), captures dans `TP3/Captures/` |
| [TP4](TP4/) | Accès VPN à l'entreprise (OpenVPN) | [Rapport TP4](TP4/Rapport_TP4.md), captures dans `TP4/ressources/` |
| [TP5](TP5/) | Services Web, DNS, DHCP et VPN | [Rapport TP5](TP5/Rapport_TP5.md), captures dans `TP5/ressources/` |
| [TP7](TP7/) | Active Directory, GPO et déploiement logiciel | [Rapport AD](TP7/Rapport_TP7_ActiveDirectory.md), [Rapport GPO](TP7/Rapport_TP7_GPO.md), captures dans `TP7/` |
| [TP8](TP8/) | Virtualisation : VMware ESXi, TrueNAS, Windows Server | [Énoncé](TP8/Enonc%C3%A9%20du%20lab.md), [Rapport de réalisation](TP8/Rapport%20de%20r%C3%A9alisation.md), captures dans `TP8/captures/` |
| [TP9](TP9/) | SAN iSCSI : ESXi, TrueNAS, Windows | [Énoncé](TP9/Enonc%C3%A9.md), [Rapport de résolution](TP9/Rapport%20de%20r%C3%A9solution.md), captures dans `TP9/ressources/` |
| [PFA](PFA/) | Projet de Fin d'Année — infrastructure réseau haute disponibilité | [Guide de déploiement](PFA/GUIDE_DEPLOIEMENT.md), configurations Access / Distribution / pfSense, énoncés, projet GNS3 (`PFA/GNS3/`) |
| [Projet-Entreprise](Projet-Entreprise/) | Cadrage et suivi du projet entreprise | Architecture, plan d'action, problématique, outils, évaluation, journal de bord |
| [Projet-Final](Projet-Final/) | Infrastructure réseau complète Computime | [Rapport final](Projet-Final/rapport%20projet%20final.md), [Document de déploiement complet](Projet-Final/Computime_Deploiement_Complet.md), `ressources/` |

## Arborescence

```text
Stage-computime/
├── TP1/                  # Installation de GNS3
├── TP2/                  # Inter-VLAN Routing (VLAN 10 / 20 / 99)
├── TP3/                  # Inter-VLAN + trunking avancé + ACL + DHCP
├── TP4/                  # VPN site-à-site OpenVPN (IOU2, pfSense, client Windows)
├── TP5/                  # Déploiement Web / DNS / DHCP / VPN
├── TP7/                  # Active Directory, GPO, partage réseau, MSI Firefox
├── TP8/                  # Lab VMware ESXi + TrueNAS + Windows Server
├── TP9/                  # Lab SAN iSCSI (ESXi ↔ TrueNAS)
├── PFA/                  # Projet de Fin d'Année (configs, énoncés, GNS3)
├── Projet-Entreprise/    # Documents de cadrage et de suivi
├── Projet-Final/         # Rapport final et document de déploiement
└── README.md
```

## Remarques

- Les rapports sont rédigés en Markdown et les captures sont stockées dans le dossier `ressources/` (ou `captures/`) de chaque TP.
- Les liens vers les captures utilisent des chemins relatifs compatibles GitHub et Obsidian.
- Les configurations réseau (`.cfg`, pfSense) et le projet GNS3 (`PFA/GNS3/`) sont fournis à titre de labo et ne contiennent pas de secrets de production.
