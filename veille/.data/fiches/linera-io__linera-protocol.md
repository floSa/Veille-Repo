---
schema: 1
depot: linera-io/linera-protocol
source_readme_sha: 2ea973b829f9f608
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# linera-io/linera-protocol

> **Infrastructure** de blockchain à microchaînes en Rust, avec applications Wasm, pour développeurs Web3.

## Le problème
Une chaîne unique fait la queue à toutes les transactions, ce qui limite débit et latence.

## Ce que ça fait vraiment
Chaque portefeuille gère des microchaînes qui échangent des messages entre elles.
Les crates vont du stockage clé-valeur (`linera-views`) au protocole (`linera-core`).
`linera-service` fournit le CLI, le proxy et les serveurs ; `linera-sdk` sert à écrire des applications Wasm.
Un réseau de test local avec robinet se lance depuis le CLI.

## Comment c'est branché
```mermaid
flowchart TD
  V["linera-views"] --> E["linera-execution"]
  E --> C["linera-chain"]
  C --> O["linera-core"]
  O --> S["linera-service"]
  K["linera-sdk"] --> X["examples"]
  X --> E
```

## Essayer
```bash
export PATH="$PWD/target/debug:$PATH"
linera net up --with-faucet --faucet-port 8080
linera wallet init --faucet $FAUCET_URL
linera query-balance "$CHAIN1"
```
Il faut d'abord compiler les binaires et définir les variables du README.

## Coût et pièges
Gratuit, Apache-2.0. Compilation Rust lourde ; prérequis détaillés dans `INSTALL.md`.
586 issues ouvertes au catalogue.

## Ce que ce n'est pas
Pas une application utilisateur.
Le README ne publie aucune mesure de débit ou de latence.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Blockchain sans usage dans un pipeline data ou IA : à ignorer sauf mission Web3 explicite.

