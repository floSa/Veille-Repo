---
schema: 1
depot: riscv/riscv-unified-db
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

# riscv/riscv-unified-db

> Base de données YAML de l'architecture RISC-V et outil qui en génère docs, en-têtes et simulateur.

## Le problème
La description de RISC-V (extensions, instructions, CSR, profils) est dispersée dans de la prose, difficile à interroger et à transformer en code.

## Ce que ça fait vraiment
Même README que riscv-software-src/riscv-unified-db (mêmes étoiles et mêmes dates : sans doute le même dépôt sous un autre nom). L'outil `riscv-udb` interroge les données validées par schémas et génère documentation, en-têtes C, générateurs Go et SystemVerilog, et un simulateur C++. Il expose aussi un serveur MCP et une extension VS Code (d'après le code).

## Comment c'est branché
```mermaid
flowchart TD
  UDB["RISC-V descriptions"] --> OBJ["database_obj.rb"]
  OBJ --> SCH["Data schemas"]
  UDB --> IDL["idl_parser.rb"]
  UDB --> GEN["Artifact generator CLI"]
  UDB --> PY["generator.py"]
  UDB --> HART["gen_cpp.rb"]
  HART --> ISS["iss.cpp"]
  UDB --> MCP["server.py"]
```

## Essayer
```bash
uvx riscv-udb --help
uv tool install riscv-udb
riscv-udb show instruction add
riscv-udb inspect encoding fff10093 --width 32
```

## Coût et pièges
Gratuit ; uv suffit pour l'usage. Simulateur C++ : GCC 14 ou Clang 17, GMP, zlib ; autres tâches : go, verilator, Java 21. Licence non identifiée par GitHub.

## Ce que ce n'est pas
Ce n'est pas une référence validée : le README prévient que les données peuvent être incorrectes. Ce n'est pas un dépôt distinct du précédent, à ne pas compter deux fois.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : intérêt limité hors conception RISC-V, mais le serveur MCP sur des données structurées est un exemple à connaître.

