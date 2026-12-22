---
schema: 1
depot: tsloughter/grpcbox
source_readme_sha: 3fcf79a674f2a8c3
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# tsloughter/grpcbox

> **Bibliothèque Erlang** pour écrire des serveurs et clients gRPC sur HTTP/2.

## Le problème
Erlang n'offre pas gRPC d'origine : il faut gérer flux, génération de code et répartition de charge.

## Ce que ça fait vraiment
Gère les appels unaires et les trois modes de flux.
Génère clients et comportements à partir des fichiers proto.
Répartit la charge, propose intercepteurs, santé et réflexion.

## Comment c'est branché
```mermaid
flowchart TD
  SU["grpcbox_sup.erl"] --> SS["grpcbox_services_sup.erl"]
  SS --> SK["grpcbox_socket.erl"]
  SK --> ST["grpcbox_stream.erl"]
  CL["grpcbox_client.erl"] --> CH["grpcbox_channel.erl"]
  CH --> SB["grpcbox_subchannel.erl"]
  SB --> ST
```

## Essayer
```bash
rebar3 as test shell
rebar3 grpc gen
rebar3 ct
```

## Coût et pièges
Erlang et rebar3 requis. Le plugin impose certaines options `gpb`.
Les tests d'interopérabilité demandent Go.

## Ce que ce n'est pas
Pas utilisable hors de l'écosystème Erlang/BEAM d'après le README.
Pas un proxy ni une passerelle gRPC.

## Alternatives
Aucune citée dans le README.

## Pour toi
Ignorer : sans service en Erlang, rien à en tirer ; en Python, gRPC est déjà couvert.

