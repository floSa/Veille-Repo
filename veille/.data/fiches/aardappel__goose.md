---
schema: 1
depot: aardappel/goose
source_readme_sha: 3c858d0cdca93e2b
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# aardappel/goose

> Langage système sans tas ni ramasse-miettes, compilé vers C, pour programmeurs de performance.

## Le problème
C++ et Rust gèrent la mémoire au prix d'allocations, d'annotations de durée de vie ou de risques.

## Ce que ça fait vraiment
Les valeurs dynamiques vivent sur des piles de données gérées par le compilateur et libérées en fin de portée.
Les références restent valides quand les tableaux grandissent, et les données imbriquées restent contiguës.
Les threads ne partagent pas de mémoire.
Le compilateur produit un fichier C et embarque TinyCC.

## Comment c'est branché
```mermaid
flowchart TD
  std["stdlib"] --> src["src compilateur"]
  samples["samples"] --> src
  src --> rt["src/runtime"]
  src --> tcc["third_party/tinycc"]
  test["test"] --> src
  bench["bench"] --> src
```

## Essayer
```bash
git clone https://github.com/aardappel/goose
cd goose
cmake -B build -DCMAKE_BUILD_TYPE=Release -DGOOSE_BUILTIN_LIBS=all
cmake --build build --config Release
build/goose samples/01_tour.goose
```

## Coût et pièges
CMake 3.27 et un compilateur C++20 pour compiler ; les programmes à threads demandent `goose build`.

## Ce que ce n'est pas
Pas un langage éprouvé en production : le dépôt date d'août 2026.
Les chiffres de vitesse viennent de ses propres benchmarks ; pas de fermetures échappantes ni de compilation séparée.

## Alternatives
Aucun dépôt alternatif nommé : C++ et Rust ne servent que de points de comparaison.

## Pour toi
À surveiller par curiosité : le modèle mémoire est intéressant pour du traitement de données, mais l'écosystème est trop jeune.

