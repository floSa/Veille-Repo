---
schema: 1
depot: SHORiN-KiWATA/Shorin-ArchLinux-Guide
source_readme_sha: a1dea562bc8390ff
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# SHORiN-KiWATA/Shorin-ArchLinux-Guide

> **Guide en chinois** pour adopter Linux au quotidien, surtout Arch, destiné aux débutants.

## Le problème
Selon l'auteur, la documentation chinoise sur Linux de bureau est datée et pauvre.

## Ce que ça fait vraiment
Couvre le choix d'une distribution, l'installation d'Arch, Linux Mint et CachyOS.
Traite bureaux, pilotes graphiques, instantanés, machines virtuelles, passthrough GPU et jeux.
Inclut un chapitre sur l'usage de l'IA et un script de configuration.

## Comment c'est branché
```mermaid
flowchart TD
  H["wiki/Home.md"] --> P["préparation de l'installation"]
  P --> A["安装ArchLinux.md"]
  A --> DE["Niri, KDE ou GNOME"]
  DE --> O["性能优化.md et 玩游戏.md"]
  H --> M["linuxmint"]
  H --> C["cachyos"]
```

## Essayer
Aucune commande dans le README. Lire les chapitres dans l'ordre.

## Coût et pièges
Gratuit. Lecture en chinois, et la plupart des parcours supposent un Windows existant pour le double amorçage.

## Ce que ce n'est pas
Ce n'est pas un guide serveur, mais de bureau. C'est un retour d'expérience personnel, non la documentation officielle.
Licence CC-BY-SA-4.0.

## Alternatives
Aucune nommée comme remplacement, hormis l'Arch Wiki cité en remerciements.

## Pour toi
À ignorer, sauf si tu lis le chinois et cherches une recette de passthrough GPU.

