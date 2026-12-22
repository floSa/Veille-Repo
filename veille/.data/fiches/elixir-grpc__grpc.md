---
schema: 1
depot: elixir-grpc/grpc
source_readme_sha: 3f97716f7d3e8dbd
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# elixir-grpc/grpc

> **Implémentation gRPC pour Elixir**, client et serveur, avec une API de flux unifiée.

## Le problème
Parler gRPC depuis Elixir demande codecs, transport HTTP/2 et gestion des flux. Les erreurs au milieu d'un flux sont délicates.

## Ce que ça fait vraiment
RPC unaires et en flux dans les trois sens, intercepteurs, TLS, compression, réflexion et transcodage HTTP. Tous les appels serveur passent par `GRPC.Stream`. Le client utilise Gun ou Mint, avec pool et reconnexion optionnelle.

## Comment c'est branché
```mermaid
flowchart TD
  C["client/connection.ex"] --> G["adapters/gun.ex"]
  C --> P["client/pool.ex"]
  G --> H["transport/http2.ex"]
  E["endpoint.ex"] --> S["server.ex"]
  S --> CW["adapters/cowboy.ex"]
  CW --> H
```

## Essayer
```bash
protoc --elixir_out=plugins=grpc:./lib -I./priv/protos helloworld.proto
```
Puis ajouter `{:grpc, "~> 0.11"}` et `{:grpc_server, "~> 0.11"}` aux dépendances de `mix.exs`.

## Coût et pièges
Il faut Elixir et `protoc`. Le serveur exige la dépendance `:grpc_server`, le client `:grpc`. L'ancienne API `send_reply/2` est dépréciée. À la reconnexion Mint, les requêtes en cours échouent et ne sont pas rejouées.

## Ce que ce n'est pas
Pas un générateur de code autonome ni une passerelle pour d'autres langages. Les numéros de version du README sont à vérifier sur Hex avant usage.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer sauf service en Elixir : un profil data ou MLOps servira plus souvent ses modèles depuis une autre pile.

