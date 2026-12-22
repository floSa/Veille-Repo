---
schema: 1
depot: jondot/sneakers
source_readme_sha: 1fe7c57c95d9b9aa
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [dernier commit ancien]
verdict: ignorer
---

# jondot/sneakers

> **Traitement en arrière-plan Ruby** sur RabbitMQ, dépôt abandonné au profit d'un successeur.

## Le problème
Consommer des files RabbitMQ de façon concurrente demande de la plomberie.

## Ce que ça fait vraiment
Des classes workers lisent une file, traitent le message puis acquittent.
Handlers de nouvelle tentative et fournisseurs de métriques.
La commande `sneakers work` démarre les workers.

## Comment c'est branché
```mermaid
flowchart TD
  A["bin/sneakers"] --> B["cli.rb"]
  B --> C["runner.rb"]
  C --> E["workergroup.rb"]
  E --> F["worker.rb"]
  F --> G["queue.rb"]
  F --> I["handlers/maxretry.rb"]
```

## Essayer
```bash
gem install sneakers
sneakers work Processor --require boot.rb
```

## Coût et pièges
Ruby et un serveur RabbitMQ nécessaires, Redis dans l'exemple. La branche main demande Ruby 3.0 ou plus.

## Ce que ce n'est pas
Plus maintenu ici : la communauté a migré vers un nouveau nom.
Pas une file de messages : RabbitMQ reste à exploiter.

## Alternatives
ruby-amqp/kicks : continuation officielle de la communauté, à choisir.

## Pour toi
À ignorer : dépôt remplacé et propre à Ruby ; partir de kicks si vous maintenez du Ruby.

