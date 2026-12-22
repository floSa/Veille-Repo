---
schema: 1
depot: DaveGamble/cJSON
source_readme_sha: a3947fea0e24b406
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# DaveGamble/cJSON

> **Analyseur JSON minimal en C89, en un fichier source et un en-tête.**

## Le problème
Le C n'a pas de JSON intégré et les grosses bibliothèques alourdissent un petit projet.

## Ce que ça fait vraiment
Analyse, construit et sérialise un arbre `cJSON`. Profondeur limitée à 1000 et allocateur remplaçable. `cJSON_Utils` est optionnel.

## Comment c'est branché
```mermaid
flowchart TD
  B["CMakeLists.txt"] --> C["cJSON.c et cJSON.h"]
  B --> U["cJSON_Utils"]
  T["tests"] --> C
  F["fuzzing"] --> C
  APP["Projet consommateur"] --> C
```

## Essayer
```bash
mkdir build
cd build
cmake ..
make
```

## Coût et pièges
Gratuit. Gestion mémoire manuelle avec `cJSON_Delete` ; non sûr entre threads sauf conditions précises.

## Ce que ce n'est pas
Pas de caractère nul dans les chaînes, seulement UTF-8, et pas de validation stricte de l'encodage. Pas fait pour le flux de très gros fichiers.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Bon choix pour du C embarqué autour d'un modèle ; en Python il n'apporte rien.

