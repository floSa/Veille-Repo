---
schema: 1
depot: OpenStarbound/OpenStarbound
source_readme_sha: a0e156bb63cf342b
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: payant
maturite: utilisable
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# OpenStarbound/OpenStarbound

> **Version modifiée du moteur Starbound**, avec correctifs et nouveautés, pour les joueurs.

## Le problème
Le jeu d'origine garde des bugs et des limites que les mods seuls ne corrigent pas.

## Ce que ça fait vraiment
Déplace l'éclairage hors du fil principal, ajoute des scripts Lua sur les ressources, le chat vocal positionnel, des commandes et des corrections de bugs. Clients et serveurs séparés du jeu d'origine.

## Comment c'est branché
```mermaid
flowchart TD
  CM["source/CMakeLists.txt"] --> V["source/vcpkg.json"]
  EX["source/extern"] --> C["source/core"]
  C --> G["source/game"]
  G --> F["source/frontend"]
  LU["doc/lua"] --> G
  CM --> TC["toolchains"]
```

## Essayer
```bash
cmake --preset=linux-release
cmake --build --preset=linux-release
```
Sinon, télécharger la dernière version stable ou l'installateur Windows.

## Coût et pièges
Il faut posséder Starbound et copier `packed.pak`. La compilation passe par CMake 3.23+ et vcpkg.

## Ce que ce n'est pas
Pas un moteur réécrit : le code dérive du code source du jeu, que l'auteur dit avoir trouvé. Aucune licence déclarée, donc statut juridique très incertain.

## Alternatives
Aucune alternative nommée dans le README pour ce moteur.

## Pour toi
Ignorer : jeu vidéo à base de code d'origine douteuse, à ne pas réutiliser.

