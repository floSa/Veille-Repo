---
schema: 1
depot: engineyard/rails_metrics
source_readme_sha: 0cceeea1eca11b03
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [dernier commit ancien]
verdict: ignorer
---

# engineyard/rails_metrics

> Moteur Rails qui enregistre les notifications ActiveSupport et affiche les requêtes et vues lentes, pour développeurs Rails.

## Le problème
Dans une application Rails, il est difficile de voir quelles requêtes, actions ou rendus de templates sont lents sans instrumenter à la main.

## Ce que ça fait vraiment
Le moteur écoute ActiveSupport::Notifications, les met dans une file en mémoire, puis des threads les écrivent en base. Une page « /rails_metrics » affiche des graphiques par requête. Seul ActiveRecord est géré ; MySQL et PostgreSQL fonctionnent, pas SQLite à cause des threads. On peut ignorer des notifications par motif ou par bloc.

## Comment c'est branché
```mermaid
flowchart TD
  EN["engine.rb"] --> MW["middleware.rb"]
  MW --> PP["payload_parser.rb"]
  PP --> AC["async_consumer.rb"]
  AC --> STO["store.rb"]
  STO --> AR["orm/active_record.rb"]
  CT["rails_metrics_controller.rb"] --> AR
  CT --> VW["index.html.erb"]
```

## Essayer
```bash
gem install rails_metrics
rails g rails_metrics Metric
```
Puis ajouter `gem "rails_metrics"` au groupe development du Gemfile, lancer la migration, redémarrer et ouvrir « /rails_metrics ».

## Coût et pièges
Gratuit (MIT). Il faut Ruby et une application Rails, plus MySQL ou PostgreSQL. Le dernier push date de 2011 : compatibilité avec les Rails actuels non documentée.

## Ce que ce n'est pas
Ce n'est pas un outil de supervision de production : le README le recommande uniquement en développement. Ce n'est pas indépendant de Rails ni de l'ORM ActiveRecord.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : stack Ruby/Rails sans rapport avec un profil data / IA / MLOps, et projet sans activité depuis 2011.

