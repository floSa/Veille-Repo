---
schema: 1
depot: diasurgical/DevilutionX
source_readme_sha: a3135d7a639d6573
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier, licence à clauses commerciales]
verdict: ignorer
---

# diasurgical/DevilutionX

> **Portage moderne de Diablo et Hellfire**, pour rejouer sur de nombreuses plateformes.

## Le problème
Le jeu d'origine tourne mal sur les systèmes actuels.

## Ce que ça fait vraiment
Moteur réécrit avec corrections et confort optionnel : barres de vie et d'expérience, écran large.
Compilé par CMake pour de multiples plateformes, avec Lua pour les extensions et des outils de modding.

## Comment c'est branché
```mermaid
flowchart TD
  CM["CMakeLists.txt"] --> SRC["Source/"]
  TP["3rdParty SDL2"] --> SRC
  SRC --> EN["Source/engine"]
  SRC --> LUA["Source/lua"]
  SRC --> PL["Source/platform"]
  TE["test/"] --> SRC
```

## Essayer
Aucune commande documentée dans le README : télécharger une release et copier `DIABDAT.MPQ`.

## Coût et pièges
Les données du jeu original sont nécessaires (ou la version shareware `spawn.mpq`).
Licence Sustainable Use : code réservé à un usage non commercial.

## Ce que ce n'est pas
Ce n'est pas un jeu gratuit complet, ni un projet lié à Blizzard.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : jeu vidéo, sans apport métier.

