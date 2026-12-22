---
schema: 1
depot: IntersectMBO/cardano-api
source_readme_sha: 0c13c5f0a588bf8b
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# IntersectMBO/cardano-api

> **Bibliothèque Haskell** pour construire, signer et interroger sur la blockchain Cardano.

## Le problème
Les bibliothèques ledger, consensus et réseau sont complexes à utiliser directement.

## Ce que ça fait vraiment
Façade `Cardano.Api` : transactions, clés, adresses, requêtes au nœud, conversions CBOR, JSON et bech32.
Inclut un client gRPC (`cardano-rpc`) et une version WebAssembly (`cardano-wasm`).

## Comment c'est branché
```mermaid
flowchart TD
  C["cabal.project"] --> A["cardano-api/src"]
  R["cardano-rpc/src"] --> A
  W["cardano-wasm/src-lib"] --> A
  J["cardano-wasm/lib-wrapper"] --> W
  P["cardano-rpc/proto"] --> R
```

## Essayer
```bash
git clone https://github.com/IntersectMBO/cardano-api
cd cardano-api
nix develop
cabal update
cabal build all --enable-tests
```

## Coût et pièges
Premier build long ; sans Nix il faut GHC, Cabal et des bibliothèques C de Cardano.
Publiée sur CHaP, pas sur Hackage.

## Ce que ce n'est pas
Pas un nœud Cardano.
`Cardano.Api.Experimental` évolue encore.

## Alternatives
Non documenté.

## Pour toi
À ignorer : développement blockchain en Haskell, hors de ton champ.

