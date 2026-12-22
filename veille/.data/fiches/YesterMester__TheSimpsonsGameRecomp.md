---
schema: 1
depot: YesterMester/TheSimpsonsGameRecomp
source_readme_sha: c97f3698ad557be6
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# YesterMester/TheSimpsonsGameRecomp

> **Portage PC natif** de The Simpsons Game, obtenu par recompilation statique de la version Xbox 360.

## Le problème
Ce jeu de 2007 n'existe que sur consoles : sur PC ou Steam Deck, il fallait l'émuler.

## Ce que ça fait vraiment
Le code PowerPC est traduit à l'avance en C++ puis compilé pour x86-64, avec le runtime ReXGlue dérivé de Xenia. Un lanceur installe le jeu depuis l'ISO, gère réglages et sauvegardes. Des fréquences supérieures à 30 images par seconde sont possibles.

## Comment c'est branché
```mermaid
flowchart TD
  iso["xdvdfs_extract.py"] --> recomp["XenonRecomp"]
  recomp --> gen["simpsons/generated"]
  gen --> build["simpsons/CMakeLists.txt"]
  sdk["rexglue-sdk"] --> build
  src["simpsons/src"] --> build
  launcher["launcher.py"] --> build
```

## Essayer
```sh
git clone https://github.com/YesterMester/TheSimpsonsGameRecomp.git
cd TheSimpsonsGameRecomp/simpsons
cmake --preset linux-amd64-relwithdebinfo \
      -DREXSDK_DIR="$PWD/../tools/rexglue-sdk"
```

## Coût et pièges
Il faut sa propre ISO, environ 5 Go et un processeur AVX2. Certaines scènes peuvent mal tourner au-dessus de 30 images par seconde.

## Ce que ce n'est pas
Ce n'est pas un produit officiel et aucun contenu du jeu n'est fourni ; le code recompilé dérive d'un exécutable protégé.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : portage de jeu pour le loisir, avec une zone juridique incertaine et rien pour la data.

