---
schema: 1
depot: paper-trail-gem/paper_trail
source_readme_sha: 7c563568b4c7f979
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

# paper-trail-gem/paper_trail

> **Un gem Ruby qui historise les modèles ActiveRecord**, pour audit et retour arrière.

## Le problème
Savoir qui a modifié un enregistrement, et le restaurer, demande sinon un journal écrit à la main.

## Ce que ça fait vraiment
Crée une ligne dans une table `versions` à chaque création, mise à jour ou suppression, avec l'état antérieur.
Permet de reconstruire un état ancien (`reify`) et de retrouver l'auteur (`whodunnit`).
Attributs ignorables ou exclus, et nombre de versions limitable.

## Comment c'est branché
```mermaid
flowchart TD
  hpt["has_paper_trail.rb"] --> mc["model_config.rb"]
  mc --> rt["record_trail.rb"]
  rt --> ev["events/update.rb"]
  ev --> ver["version_concern.rb"]
  ver --> rei["reifier.rb"]
  ver --> ser["serializers/yaml.rb"]
```

## Essayer
```bash
bundle exec rails generate paper_trail:install
bundle exec rails db:migrate
```

## Coût et pièges
Gratuit ; Ruby 3.2 et ActiveRecord 7.1 à 8.1 pour les versions récentes. La table `versions` grossit sans limite par défaut.

## Ce que ce n'est pas
Ce n'est pas un stockage de différences : chaque version contient l'objet complet.
Il ne gère pas la réutilisation d'identifiants.

## Alternatives
Aucun gem concurrent nommé dans l'extrait ; les bibliothèques citées ne font que comparer des textes.

## Pour toi
À ignorer hors Rails ; l'idée de conserver l'état antérieur reste utile pour concevoir un audit de données.

