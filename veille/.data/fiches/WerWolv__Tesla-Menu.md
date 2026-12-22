---
schema: 1
depot: WerWolv/Tesla-Menu
source_readme_sha: 75601761fa1a3510
ecrite_le: 2026-12-22
nature: extension
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, dernier commit ancien, matière insuffisante]
verdict: ignorer
---

# WerWolv/Tesla-Menu

> **Menu d'overlays** pour console Switch modifiée, chargé par nx-ovlloader.

## Le problème
Sans menu, on ne peut pas choisir quel overlay homebrew afficher.

## Ce que ça fait vraiment
Il liste les fichiers `.ovl` du dossier `/switch/.overlays` et charge celui qu'on choisit.
Un overlay est un fichier `.nro` renommé.

## Comment c'est branché
```mermaid
flowchart TD
  SUB[".gitmodules"] --> MK["Makefile"]
  SRC["source/main.cpp"] --> MK
  LOGO["data/logo.bin"] --> MK
  MK --> OVL["overlay .ovl"]
  LOAD["nx-ovlloader"] --> OVL
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Gratuit, mais suppose une Switch capable d'exécuter du homebrew et nx-ovlloader. Aucun push depuis 2023.

## Ce que ce n'est pas
Pas un outil de piratage à lui seul, ni un logiciel pour console non modifiée.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer, car c'est un homebrew de console inactif et sans lien avec ton métier.

