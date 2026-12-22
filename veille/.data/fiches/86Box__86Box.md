---
schema: 1
depot: 86Box/86Box
source_readme_sha: c9d3ae5c0ba608a6
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# 86Box/86Box

> **Émulateur x86** bas niveau pour faire tourner d'anciens systèmes PC à partir de 1981.

## Le problème
Les anciens logiciels dépendent d'un matériel précis que les hyperviseurs modernes n'imitent pas.

## Ce que ça fait vraiment
Émule des processeurs du 8086 à la génération Celeron Mendocino, avec priorité à la précision.
Imite de nombreuses cartes mères, vidéo, son, réseau et disques.
Fait tourner MS-DOS, anciens Windows, OS/2, Linux ou BeOS.
Inclut un gestionnaire de machines virtuelles.

## Comment c'est branché
```mermaid
flowchart TD
  QT["src/qt interface"] --> MAIN["src/86box.c"]
  MAIN --> CPU["src/cpu"]
  MAIN --> VID["src/video"]
  MAIN --> SND["src/sound"]
  CMAKE["CMakeLists.txt"] --> MAIN
  TEST["tests"] --> VID
```

## Essayer
Aucune commande d'installation documentée ; l'option `--vmpath` sert à gérer plusieurs machines à la main.

## Coût et pièges
4 Go de RAM et un processeur 64 bits au minimum. La plus grande part de l'émulation est mono-fil, un processeur rapide par coeur compte.

## Ce que ce n'est pas
Ce n'est pas un hyperviseur rapide pour des systèmes modernes. Le README ne fournit ni systèmes d'exploitation ni logiciels.

## Alternatives
Aucun autre émulateur nommé dans le README, seulement des gestionnaires de machines tiers.

## Pour toi
À ignorer : rétro-informatique sans lien avec la data ou l'IA.

