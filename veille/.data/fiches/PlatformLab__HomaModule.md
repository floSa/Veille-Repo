---
schema: 1
depot: PlatformLab/HomaModule
source_readme_sha: fd4f26d280608570
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: surveiller
---

# PlatformLab/HomaModule

> **Module noyau Linux implémentant le protocole de transport Homa pour centres de données.**

## Le problème
TCP gère mal la latence de queue des petits messages dans un réseau de centre de données chargé.
Les requêtes courtes attendent derrière les grosses.

## Ce que ça fait vraiment
Il expose des sockets Homa, avec une API différente de TCP, et gère l'envoi, la réception et les crédits (grants).
Il fournit des outils de banc d'essai comme `cp_node` et `cp_bench`, et des métriques dans `/proc/net/homa_metrics`.
L'auteur annonce une latence au 99e centile meilleure que TCP sur ses charges. Une intégration dans le noyau Linux est en cours.

## Comment c'est branché
```mermaid
flowchart TD
  PL["homa_plumbing.c"] --> SK["homa_sock.c"]
  SK --> RPC["homa_rpc.c"]
  RPC --> OUT["homa_outgoing.c"]
  RPC --> INC["homa_incoming.c"]
  INC --> GR["homa_grant.c"]
  OUT --> QD["homa_qdisc.c"]
  UT["util/cp_node.cc"] --> PL
```

## Essayer
L'installation est décrite dans `INSTALL.md`. Commandes citées par le README :
```bash
cp_node server
cp_node client
cp_bench -n 10 -w w4 -b 20 -B homa_vs_tcp
```

## Coût et pièges
Module à compiler pour un noyau précis (6.17.8 testé), sur plusieurs machines pour un test réaliste.
L'API change encore ; la gestion de l'incast manque.

## Ce que ce n'est pas
Pas un remplacement transparent de TCP : les applications doivent être adaptées.
Aucune licence déclarée au catalogue, ce qui bloque la réutilisation.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller si tu t'intéresses au réseau des clusters d'entraînement : l'idée est pertinente, mais l'usage reste de la recherche.

