---
schema: 1
depot: sirius-db/sirius
source_readme_sha: 3c33c4391fee677a
ecrite_le: 2026-12-22
nature: extension
deploiement: compilation
prerequis: [GPU]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: []
verdict: surveiller
---

# sirius-db/sirius

> Moteur analytique GPU branché sur DuckDB via Substrait, pour accélérer les requêtes SQL.

## Le problème
Les requêtes analytiques lourdes sur CPU coûtent du temps et de l'argent, et migrer vers un moteur GPU impose souvent de réécrire.

## Ce que ça fait vraiment
Extension DuckDB qui intercepte les requêtes dans l'optimiseur et les exécute sur GPU avec cuDF, sans réécriture. Elle déborde vers la mémoire hôte puis le disque, lit Parquet et le format DuckDB, et peut épingler des tables, compressées ou non, en mémoire. Les opérateurs non gérés retombent sur le CPU.

## Comment c'est branché
```mermaid
flowchart TD
  EXT["sirius-duckdb/src"] --> INC["include/sirius"]
  INC --> PLAN["src/planner"]
  PLAN --> OP["src/op"]
  SCAN["src/scan_manager"] --> OP
  COMP["src/compression"] --> SCAN
  OP --> CUDA["src/cuda"]
  TST["test/cpp"] --> OP
```

## Essayer
```bash
git clone --no-recurse-submodules https://github.com/sirius-db/sirius.git
cd sirius
git submodule update --init --depth=1 --jobs 5 duckdb substrait cucascade sirius-duckdb/duckdb sirius-duckdb/extension-ci-tools
pixi run make TEST_BUILD_TARGET=
pixi run duckdb
```

## Coût et pièges
GPU NVIDIA Turing ou plus récent, CUDA 12 ou 13, Linux avec `io_uring` autorisé (à vérifier en conteneur). Le paquet Python DuckDB 1.5 ne charge pas l'extension : il faut la révision épinglée.

## Ce que ce n'est pas
Ce n'est pas un moteur complet : pas de fonctions `WINDOW` ni d'`ASOF JOIN`, types imbriqués absents, repli CPU silencieux. Starrocks est annoncé, pas livré.

## Alternatives
Aucune alternative directe nommée dans le README.

## Pour toi
À essayer sur une charge TPC-H ou tes agrégations Parquet si tu as un GPU : le gain se mesure sans toucher au SQL, mais la couverture reste partielle.

