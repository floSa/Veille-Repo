---
schema: 1
depot: toptal/granite
source_readme_sha: 19b294ce9a655218
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# toptal/granite

> **Framework d'architecture d'actions métier pour applications Ruby on Rails.**

## Le problème
La logique métier s'éparpille entre modèles et contrôleurs Rails.

## Ce que ça fait vraiment
Une action vérifie politiques et préconditions, exécute ses étapes dans une transaction.
Des projecteurs l'exposent par le routage Rails.
Des matchers RSpec aident à la tester.

## Comment c'est branché
```mermaid
flowchart TD
  H["granite/controller.rb"] --> J["dispatcher.rb"]
  J --> A["action.rb"]
  A --> C["policies.rb"]
  A --> B["preconditions.rb"]
  A --> D["steps.rb"]
  D --> E["transaction_manager.rb"]
  A --> F["projector.rb"]
```

## Essayer
```bash
gem install granite
bin/setup
docker-compose up
rspec
```

## Coût et pièges
Gratuit (MIT). Demande Ruby et Rails ; Docker pour les tests du dépôt.
Le plugin RuboCop demande RuboCop 1.72+.

## Ce que ce n'est pas
Pas un remplacement de Rails.
Le README renvoie à une documentation externe pour l'usage.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : architecture Rails, hors de ta pile Python et ML.

