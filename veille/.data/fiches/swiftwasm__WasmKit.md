---
schema: 1
depot: swiftwasm/WasmKit
source_readme_sha: e0b15f59ad8c1ca0
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# swiftwasm/WasmKit

> **Runtime WebAssembly écrit en Swift, embarquable et utilisable en ligne de commande.**

## Le problème
Exécuter du WebAssembly depuis Swift ou sur du matériel contraint exige un moteur léger.
Les moteurs en C ou Rust ajoutent des dépendances.

## Ce que ça fait vraiment
Analyse le format binaire et texte (WAT), valide et exécute, avec un support WASI partiel.
Cœur sans dépendance externe ni Foundation, compatible Embedded Swift.
Le Component Model est en cours ; le GC WebAssembly n'est pas implémenté.

## Comment c'est branché
```mermaid
flowchart TD
  WAT["Sources/WAT"] --> WK["Sources/WasmKit"]
  WASI["Sources/WASI"] --> WK
  WIT["Sources/WIT"] --> OVL["WITOverlayGenerator"]
  OVL --> WK
  UT["VMGen.swift"] --> WK
  TS["Tests"] --> WK
```

## Essayer
```sh
git clone https://github.com/swiftwasm/WasmKit.git
cd WasmKit
swift run wasmkit-cli run ./Examples/wasm/hello.wasm
```

## Coût et pièges
Gratuit ; toolchain Swift requise (incluse à partir de Swift 6.2 sur Linux et macOS).
WASI 0.1 n'est pas complet.

## Ce que ce n'est pas
Pas un moteur à compilation JIT documenté, ni un environnement de navigateur.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : utile seulement si tu écris du Swift, ce qui n'est pas la pile data habituelle.

