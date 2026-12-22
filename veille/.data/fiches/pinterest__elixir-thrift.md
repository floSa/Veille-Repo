---
schema: 1
depot: pinterest/elixir-thrift
source_readme_sha: bc0be22e45b22642
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [dernier commit ancien]
verdict: ignorer
---

# pinterest/elixir-thrift

> **Implémentation de Thrift en Elixir, avec génération de code, clients et serveurs.**

## Le problème
Parler à des services Thrift depuis Elixir passe par l'implémentation Erlang d'Apache.
Elle interprète les structures à chaque sérialisation.

## Ce que ça fait vraiment
Parse l'IDL et génère du code Elixir propre à chaque structure et service.
Fournit clients et serveurs au protocole binaire avec transport framed.
Une tâche Mix automatise la génération.

## Comment c'est branché
```mermaid
flowchart TD
  MIX["compile.thrift.ex"] --> PAR["parser.ex"]
  LEX["thrift_lexer.xrl"] --> PAR
  PAR --> AST["ast.ex"]
  AST --> GEN["generator.ex"]
  GEN --> CLI["framed/client.ex"]
  GEN --> SRV["framed/server.ex"]
```

## Essayer
```bash
pip install thrift-tools
sudo thrift-tool --iface eth0 --port 9090 dump --show-all --pretty
```
La dépendance Mix s'ajoute à `mix.exs` : `{:thrift, github: "pinterest/elixir-thrift"}`.

## Coût et pièges
Gratuit. Seuls le protocole binaire et le transport framed sont pris en charge, et la version 2.0 était annoncée comme en cours.

## Ce que ce n'est pas
Ce n'est pas une implémentation Thrift où protocoles et transports se combinent librement.
Dernier push en 2023.

## Alternatives
Aucun dépôt nommé ; le README se compare à l'implémentation Erlang d'Apache Thrift.

## Pour toi
À ignorer sauf service Thrift en Elixir : niche et sans activité récente.

