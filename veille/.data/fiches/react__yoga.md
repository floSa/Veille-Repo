---
schema: 1
depot: react/yoga
source_readme_sha: ea487ee702c37325
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# react/yoga

> **Moteur de mise en page** flexbox embarquable en C++, pour auteurs de frameworks d'interface.

## Le problème
Reproduire le calcul flexbox de façon cohérente hors d'un navigateur est complexe.

## Ce que ça fait vraiment
Le cœur C++20 calcule les positions à partir de styles et de nœuds. Il est lié à Android par JNI et au web par WebAssembly. Des tests sont générés à partir du rendu de Chrome.

## Comment c'est branché
```mermaid
flowchart TD
  ST["yoga/style"] --> AL["yoga/algorithm"]
  ND["yoga/node"] --> AL
  AL --> J["java/jni"]
  AL --> JS["javascript/src"]
  GN["gentest"] --> TS["tests/generated"]
  TS --> AL
```

## Essayer
```sh
./unit_tests Debug
./unit_tests Release
```

## Coût et pièges
Gratuit sous MIT. CMake et compilateur C++20 ; yarn classic pour générer les tests.

## Ce que ce n'est pas
Pas une bibliothèque d'affichage : elle calcule des positions, sans dessiner.

## Alternatives
Non documenté.

## Pour toi
À ignorer, car c'est une brique basse d'interface sans usage data ou IA.

