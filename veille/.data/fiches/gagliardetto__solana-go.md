---
schema: 1
depot: gagliardetto/solana-go
source_readme_sha: 446b6f3c35bf9cf0
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# gagliardetto/solana-go

> **SDK Go** pour dialoguer avec Solana par JSON-RPC et WebSocket, pour développeurs blockchain.

## Le problème
Construire, signer et suivre des transactions Solana à la main est verbeux et fragile.

## Ce que ça fait vraiment
Il couvre l'API RPC et les abonnements WebSocket, construit et signe les transactions.
Il fournit des clients pour certains programmes (système, SPL token, Metaplex) et le décodage Borsh.
Il prend en charge le format de transaction V1 (SIMD-0385) ; une branche v2 est en version candidate.

## Comment c'est branché
```mermaid
flowchart TD
  K["keys.go"] --> TX["message.go transactions"]
  B["base58"] --> K
  P["programs/token"] --> TX
  TX --> R["rpc/client.go"]
  R --> W["rpc/ws"]
  R --> C["confirmation"]
  C --> S["sendAndConfirmTransaction"]
```

## Essayer
```bash
go get github.com/gagliardetto/solana-go@latest
```

## Coût et pièges
Go 1.25 minimum et un fournisseur RPC, souvent limité en débit. Code non audité, API susceptibles de changer ; les exemples manipulent des clés privées.

## Ce que ce n'est pas
Pas un cadre pour écrire des programmes on-chain. La couverture des programmes natifs et SPL reste partielle.

## Alternatives
- anchor-go : à préférer en complément pour générer des clients de programmes Anchor.

## Pour toi
À ignorer : Go et blockchain, sans recoupement avec un profil data ou MLOps.

