---
schema: 1
depot: vivy-company/vvterm
source_readme_sha: 9011180ee8fa6ca4
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence copyleft]
verdict: surveiller
---

# vivy-company/vvterm

> **Terminal SSH pour iOS et macOS avec synchronisation des serveurs.**

## Le problème
Administrer des serveurs depuis un iPhone ou un Mac demande un terminal correct et des identifiants synchronisés.

## Ce que ça fait vraiment
Rendu par Ghostty, transport par libssh2 et OpenSSL, synchronisation CloudKit et identifiants stockés localement dans le Keychain. Une Live Activity est prévue comme cible. Code organisé en domaine, application, infrastructure et interface.

## Comment c'est branché
```mermaid
flowchart TD
  IOS["VVTerm-iOS"] --> A["VVTermApp.swift"]
  MAC["VVTerm-macOS"] --> A
  A --> CV["ContentView.swift"]
  CV --> FT["VVTerm/Features"]
  FT --> CR["VVTerm/Core"]
  LA["VVTermLiveActivity"] --> SH["VVTermShared"]
  BS["scripts/build.sh"] --> CR
```

## Essayer
```bash
brew install zig cmake
git clone https://github.com/vivy-company/vvterm.git
cd vvterm
./scripts/build.sh all
open VVTerm.xcodeproj
```

## Coût et pièges
Compilation réservée aux Mac Apple Silicon avec Xcode 16, Zig et CMake. La licence GPL et un accord de contributeur s'appliquent.

## Ce que ce n'est pas
Ce n'est pas un terminal Linux ou Windows. Le README ne documente ni le prix ni un canal de distribution binaire.

## Alternatives
Aucune citée dans le README.

## Pour toi
À surveiller si tu pilotes des machines d'entraînement depuis un iPhone ou un Mac ; sinon sans intérêt.

