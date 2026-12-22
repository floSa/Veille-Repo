---
schema: 1
depot: dfinity/ic-hs
source_readme_sha: 9afaf4a2a18c3cfe
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [archivé, dernier commit ancien]
verdict: ignorer
---

# dfinity/ic-hs

> **Implémentation de référence** en Haskell de l'Internet Computer, pour tester canisters et réplicas.

## Le problème
Vérifier la conformité à la spécification de l'interface demande un modèle et une suite de tests.

## Ce que ça fait vraiment
`ic-ref` sert une simulation locale, `ic-ref-test` joue les tests de conformité.
`ic-ref-run` exécute des scénarios sans réseau, `ic-request-id` calcule les identifiants de requête.

## Comment c'est branché
```mermaid
flowchart TD
  B["bin/ic-ref.hs"] --> H["Ref/HTTP.hs"]
  H --> R["IC/Ref.hs"]
  R --> I["Canister/Imp.hs"]
  I --> W["Wasm/Winter.hs"]
  R --> C["Certificate/Validate.hs"]
  T["bin/ic-ref-test.hs"] --> U["universal-canister"]
```

## Essayer
```bash
cabal run ic-ref-test
nix run -f . -c ic-ref
```

## Coût et pièges
Nix conseillé, sans cache public : la compilation est à ta charge.

## Ce que ce n'est pas
Pas un réplica de production ; dépôt archivé.

## Alternatives
Non documenté.

## Pour toi
À ignorer : outil blockchain archivé, hors de ton champ.

