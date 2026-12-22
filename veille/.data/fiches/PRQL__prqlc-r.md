---
schema: 1
depot: PRQL/prqlc-r
source_readme_sha: 479c6e697b18e862
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# PRQL/prqlc-r

> **Liaisons R du compilateur PRQL** pour écrire des requêtes en pipeline compilées en SQL.

## Le problème
Le SQL imbriqué se lit mal pour des transformations en chaîne.

## Ce que ça fait vraiment
`prql_compile()` traduit du PRQL (version 0.13.5) en SQL via la bibliothèque Rust `prqlc`. Un moteur knitr permet des blocs PRQL dans les documents, et `tidyquery` peut convertir le SQL en dplyr.

## Comment c'est branché
```mermaid
flowchart TD
  KN["R/knitr-engine.R"] --> CMP["R/compile.R"]
  CMP --> WR["000-wrappers.R"]
  WR --> INIT["src/init.c"]
  INIT --> LIB["src/rust/src/lib.rs"]
  CONF["configure"] --> PREP["tools/prep-lib.R"]
  PREP --> LIB
```

## Essayer
```r
install.packages("prqlr")
library(prqlr)
"from mtcars | filter cyl > 6" |> prql_compile() |> cat()
```

## Coût et pièges
R 4.2.0+ ; la compilation depuis les sources demande Rust 1.84.0+, évitable avec les binaires.

## Ce que ce n'est pas
Ce n'est pas un moteur de requêtes : il génère du SQL, à exécuter ailleurs.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer en Python : PRQL vaut le détour pour des analyses SQL, mais ce paquet ne sert que les utilisateurs de R.

