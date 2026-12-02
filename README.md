# KM-0 : pirate la Volta GT 🚗

CTF de **hacking automobile** jouable dans le navigateur. Volta Motors (constructeur fictif) t'engage pour auditer sa berline électrique connectée avant sa commercialisation.

## Jouer
Ouvre `index.html` dans un navigateur, ou active GitHub Pages (Settings → Pages → branche `main`, dossier `/`).
puis enfin site est en ligne sur https://vbenji23.github.io/km0-ctf/

## Les 10 défis (1550 points)
| # | Défi | Catégorie | Points |
|---|------|-----------|--------|
| 1 | Inspection avant livraison | Recon | 50 |
| 2 | Écoute le bus | CAN | 100 |
| 3 | Portière ouverte | CAN (rejeu) | 100 |
| 4 | Kilomètre zéro | CAN (injection) | 150 |
| 5 | Strings dans le firmware | Reverse | 150 |
| 6 | Seed & Key | Diagnostic UDS | 250 |
| 7 | RollJam | Radio 433 MHz | 200 |
| 8 | Médiathèque trop curieuse | Web (path traversal) | 200 |
| 9 | Où est le prototype ? | API (IDOR) | 200 |
| 10 | Freinage fantôme | Forensic | 150 |

Format des flags : `KM0{...}`

## Outils simulés
- **Terminal CAN** : `candump`, `cansend`, `uds` (services 0x10, 0x22, 0x27, 0x3E)
- **Firmware** : hexdump du calculateur d'habitacle (BCM)
- **Radio** : trames OOK démodulées d'une clé à code tournant
- **Écran multimédia** : lecteur de médias vulnérable
- **API télématique** : cloud du constructeur
- **Boîte noire** : journal EDR d'un accident

## Notions abordées
Bus CAN, rejeu de trames, falsification de compteur, UDS Security Access (seed/key), analyse de firmware, attaque RollJam, path traversal avec filtre non récursif, IDOR, analyse forensic.

> Tout est fictif et tourne côté client : lire le JavaScript, c'est tricher. Projet pédagogique, à ne pas reproduire sur un vrai véhicule sans autorisation.

Auteur : Benjamin Vincenti — Guardia Cyber School
