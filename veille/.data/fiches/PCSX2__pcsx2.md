---
schema: 1
depot: PCSX2/pcsx2
source_readme_sha: 739358ce872c2480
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

# PCSX2/pcsx2

> **Émulateur PlayStation 2** libre pour Windows, Linux et Mac.

## Le problème
Les jeux PS2 ne tournent pas sur un PC sans émuler son matériel.

## Ce que ça fait vraiment
Il combine interpréteurs et recompilateurs MIPS avec une machine virtuelle gérant la mémoire.
Des sous-systèmes émulent le graphique, le son, le disque et les périphériques.
Une interface Qt inclut réglages et débogueur.

## Comment c'est branché
```mermaid
flowchart TD
  UI["pcsx2-qt"] --> CORE["Emulation Core"]
  CORE --> GS["pcsx2/GS"]
  CORE --> SPU["SPU2"]
  CORE --> CD["CDVD"]
  CORE --> DEV["DEV9"]
  CORE --> DBG["DebugTools"]
```

## Essayer
Aucune commande documentée : télécharger les installateurs depuis le site du projet.

## Coût et pièges
Gratuit, mais il faut un BIOS extrait d'une console PS2 légitimement possédée.
La configuration matérielle est décrite dans la documentation externe.

## Ce que ce n'est pas
Il ne fournit ni jeux ni BIOS.
Toute la ludothèque n'est pas garantie compatible.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : émulateur de console, sans application à la data, l'IA ou le MLOps.

