---
schema: 1
depot: riscv-software-src/riscv-unified-db
source_readme_sha: ae6731831f6d0776
ecrite_le: 2026-12-19
nature: outil
deploiement: pip
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: fondation
alertes: [licence à vérifier]
verdict: surveiller
---

# riscv-software-src/riscv-unified-db

> Base de données YAML de l'architecture RISC-V et outil qui en génère docs, en-têtes et simulateur.

## Le problème
La description de RISC-V (extensions, instructions, CSR, profils) est dispersée dans des documents de prose, difficiles à interroger et à réutiliser pour produire du code.

## Ce que ça fait vraiment
Le dépôt contient les données en YAML validées par des schémas JSON. L'outil `riscv-udb` les interroge (`show instruction add`, `inspect encoding`) et génère documentation, en-têtes, encodages et un simulateur C++ (ISS). Le README avertit que les schémas et API changent souvent et que les données peuvent être fausses ; les encodages sont vérifiés contre LLVM. Migration de Ruby vers Python en cours.

## Comment c'est branché
Schéma simplifié d'après la fiche (diagramme fourni, réduit).
```mermaid
flowchart TD
  YAML["YAML Files"] --> SV["Schema Validation"]
  SV --> DB["Core Database"]
  IDL["IDL Compiler"] <--> DB
  CM["Configuration Manager"] --> HTML["HTML Documentation"]
  CM --> PDF["PDF Generator"]
  CM --> MAN["Manual Generator"]
```

## Essayer
```bash
uvx riscv-udb --help
uv tool install riscv-udb
riscv-udb show instruction add
riscv-udb inspect encoding fff10093 --width 32
```

## Coût et pièges
Gratuit ; seul uv est requis pour l'usage. Le simulateur C++ demande GCC 14 ou Clang 17, GMP, zlib ; d'autres tâches exigent go, verilator, Java 21. Licence présente mais non identifiée par GitHub.

## Ce que ce n'est pas
Ce n'est pas une source normative : les données sont en chantier. Ce n'est pas un outil généraliste, il ne sert qu'à l'écosystème RISC-V.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : utile seulement si tu travailles sur du matériel ou des compilateurs RISC-V ; sinon hors sujet pour un profil data / IA.

