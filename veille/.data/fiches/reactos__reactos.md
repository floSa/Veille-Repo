---
schema: 1
depot: reactos/reactos
source_readme_sha: 9ee99b481592fc20
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# reactos/reactos

> **Système d'exploitation libre** compatible avec les applications et pilotes de Windows NT.

## Le problème
Des logiciels et pilotes anciens pour Windows n'ont pas d'alternative libre hors de Wine sous Linux.

## Ce que ça fait vraiment
Réimplémente noyau, gestion des fenêtres, pilotes, réseau et API Win32, la partie utilisateur reposant largement sur Wine. Cible surtout Windows Server 2003, avec un œil sur Vista et au-delà.

## Comment c'est branché
```mermaid
flowchart TD
  A["Applications Windows"] --> API["winuser.h Win32"]
  API --> WS["win32ss"]
  WS --> K["ntoskrnl"]
  K --> D["drivers"]
  N["tcpip"] --> K
  S["services"] --> K
```

## Essayer
```bash
configure.sh
ninja bootcd
```
Des images quotidiennes sont aussi disponibles.

## Coût et pièges
Gratuit, GPL-2.0. Compilation avec RosBE ou MSVC 2019+, installation sur partition FAT16 ou FAT32 (BtrFS expérimental).

## Ce que ce n'est pas
Qualité alpha : peut corrompre les données du disque, à tester en machine virtuelle. Ce n'est pas une surcouche de Linux.

## Alternatives
- Wine : exécute des applications Windows sur un autre système, sans le remplacer.

## Pour toi
À ignorer, car un système alpha ne sert à aucune charge data ou IA.

