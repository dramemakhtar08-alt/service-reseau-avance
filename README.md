# Service Réseau Avancé – Travaux Pratiques

**Université Cheikh Anta Diop – École Supérieure Polytechnique**
Département Génie Informatique – Licence 3 GLSI A
Enseignant : Dr. KEBA GUEYE – Année 2026-2027
Auteur : El Hadji Makhtar DRAMÉ

Ce dépôt regroupe l'ensemble des TP réalisés dans le module **Service réseau avancé**.
Chaque TP possède son propre dossier avec un `README.md` (compte rendu) et un dossier `images/` (captures d'écran).

## Liste des TP

| N° | TP | Sujet | Compte rendu |
|----|----|-------|--------------|
| 1 | DHCP Kea + MariaDB | Serveur DHCP Kea avec stockage des baux dans MariaDB | [Voir](./01-tp-dhcp-kea-mariadb/README.md) |
| 2 | Accès distant sécurisé | SSH, tunnels, VNC, RDP et noVNC | [Voir](./02-tp-acces-distant-ssh/README.md) |
| 3 | DNS secondaire | Serveur secondaire ns2 pour groupe3.lab (réseau 192.168.3.0/24), TSIG, haute disponibilité | [Voir](./03-tp-dns-secondaire/README.md) |

## Structure du dépôt

```
service-reseau-avance/
├── README.md
├── 01-tp-dhcp-kea-mariadb/
│   ├── README.md
│   └── images/
├── 02-tp-acces-distant-ssh/
│   ├── README.md
│   └── images/
└── 03-tp-dns-secondaire/
    ├── README.md
    └── images/
```

## Environnement commun

- Machines virtuelles sous VirtualBox
- Serveur : Ubuntu
- Client : Ubuntu / Windows selon le TP
