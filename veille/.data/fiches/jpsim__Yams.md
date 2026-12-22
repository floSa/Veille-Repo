---
schema: 1
depot: jpsim/Yams
source_readme_sha: 543b779f90fee647
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: ignorer
---

# jpsim/Yams

> **Un analyseur et générateur YAML pour Swift, bâti sur LibYAML.**

## Le problème
Manipuler du YAML en Swift sans bibliothèque impose d'appeler LibYAML en C.

## Ce que ça fait vraiment
Trois niveaux d'API : types `Codable`, types standard Swift, et l'arbre natif `Yams.Node`.
Encode et décode dans les deux sens.
S'intègre à Combine via `TopLevelDecoder` et peut produire des collections `NSMutable*`.

## Comment c'est branché
```mermaid
flowchart TD
  C["Sources/CYaml parser.c"] --> P["Parser.swift"]
  P --> N["Node.swift"]
  N --> K["Constructor.swift"]
  N --> D["Decoder.swift"]
  E["Encoder.swift"] --> N
  N --> M["Emitter.swift"]
```

## Essayer
```bash
cmake -B /path/to/build -G Ninja -S /path/to/yams -DCMAKE_BUILD_TYPE=Release
cmake --build /path/to/build
```

## Coût et pièges
Demande Xcode 14+ ou Swift 5.7+ (ou CMake et Ninja).
Le décodage en types standard est le plus coûteux, l'inférence étant faite d'avance.

## Ce que ce n'est pas
Ce n'est pas une bibliothèque Python ni un validateur de schéma.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer hors développement Swift, puisque Python a ses propres analyseurs YAML.

