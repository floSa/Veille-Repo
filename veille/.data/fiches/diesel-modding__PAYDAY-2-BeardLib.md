---
schema: 1
depot: diesel-modding/PAYDAY-2-BeardLib
source_readme_sha: 680893735002e3d4
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# diesel-modding/PAYDAY-2-BeardLib

> **Bibliothèque de modding** PAYDAY 2 pour ajouter braquages et objets sans écrire de code.

## Le problème
Ajouter du contenu au jeu à la main demande du Lua et des manipulations de fichiers.

## Ce que ça fait vraiment
`Core.lua` charge `ModCore`, qui lit la définition XML d'un mod.
Des modules de contenu (masques, niveaux, armes) sont instanciés.
Des hooks branchent le tout dans le jeu.

## Comment c'est branché
```mermaid
flowchart TD
  MT["mod.txt"] --> CR["Core.lua"]
  MX["main.xml"] --> MC["ModCore.lua"]
  CR --> MC
  MC --> MB["ModuleBase.lua"]
  MB --> MG["MaskModule.lua"]
  MB --> ML["LevelModule.lua"]
  HK["GeneralHooks.lua"] --> MC
```

## Essayer
Aucune commande : télécharger la version stable sur modworkshop.

## Coût et pièges
Il faut PAYDAY 2 et SuperBLT. Depuis la version 5.1.0, seul Diesel 3.0 64 bits est pris en charge.

## Ce que ce n'est pas
Ce n'est pas un mod jouable en soi.
Ce n'est pas un moteur réutilisable hors du jeu.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : modding de jeu ; la définition déclarative par XML n'a rien de nouveau.

