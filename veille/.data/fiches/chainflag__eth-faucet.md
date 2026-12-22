---
schema: 1
depot: chainflag/eth-faucet
source_readme_sha: 5186943d2c080866
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# chainflag/eth-faucet

> Robinet web distribuant de petites sommes d'Ether sur des réseaux de test ou privés.

## Le problème
Les développeurs ont besoin d'Ether de test. Les envois manuels sont fastidieux et exposés aux abus.

## Ce que ça fait vraiment
Binaire Go avec frontend Svelte embarqué, qui signe et envoie les transactions depuis une clé privée ou un keystore.
Limite les demandes par adresse et par IP, avec captcha hCaptcha.
Le nombre de proxys se déclare pour éviter l'usurpation de `X-Forwarded-For`.

## Comment c'est branché
```mermaid
flowchart TD
  FS["web/src/Faucet.svelte"] --> EM["web/embed.go"]
  EM --> SV["internal/server/server.go"]
  CMD["cmd/server.go"] --> SV
  SV --> MW["server/middleware.go"]
  SV --> TX["chain/transaction.go"]
  TX --> KS["chain/keystore.go"]
```

## Essayer
```bash
docker run -d -p 8080:8080 -e WEB3_PROVIDER=rpc_endpoint -e PRIVATE_KEY=hex_private_key chainflag/eth-faucet:1.2.0
```

## Coût et pièges
Il faut un point d'accès RPC et un compte approvisionné. La clé privée passe en variable d'environnement : ne jamais y mettre de fonds réels.

## Ce que ce n'est pas
Ce n'est pas un outil pour le réseau principal ni un portefeuille.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : outil de développement blockchain, sans lien avec la data ou l'IA.

