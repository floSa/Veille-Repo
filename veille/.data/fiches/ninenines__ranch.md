---
schema: 1
depot: ninenines/ranch
source_readme_sha: 51ff0e0c1e322d5a
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: ignorer
---

# ninenines/ranch

> **Un pool d'acceptation de connexions TCP pour applications Erlang.**

## Le problème
Accepter et limiter beaucoup de connexions TCP proprement demande une supervision soignée.

## Ce que ça fait vraiment
Gère des listeners avec transport et protocole au choix.
Limite les connexions simultanées par pool.
Permet de mettre à niveau le pool d'acceptors sans fermer les sockets ouvertes.
Fonctionne seul ou embarqué dans une autre application.

## Comment c'est branché
```mermaid
flowchart TD
  API["src/ranch.erl"] --> L["src/ranch_listener_sup.erl"]
  L --> A["src/ranch_acceptors_sup.erl"]
  L --> C["src/ranch_conns_sup.erl"]
  A --> W["src/ranch_acceptor.erl"]
  W --> T["src/ranch_transport.erl"]
  C --> P["src/ranch_protocol.erl"]
```

## Essayer
```bash
make docs
make install-docs
```

## Coût et pièges
Demande un environnement Erlang. Gratuit ; l'auteur sollicite du parrainage.

## Ce que ce n'est pas
Ce n'est pas un serveur HTTP : il ne fait qu'accepter les connexions, le protocole est à écrire.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer hors écosystème Erlang ou Elixir, car tes services de modèles passent par d'autres serveurs.

