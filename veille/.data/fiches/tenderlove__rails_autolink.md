---
schema: 1
depot: tenderlove/rails_autolink
source_readme_sha: 356b56b11e7f5c74
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [dernier commit ancien]
verdict: ignorer
---

# tenderlove/rails_autolink

> **Gem Ruby** qui rend à Rails la méthode `auto_link`, pour les applications migrées.

## Le problème
Rails 3.1 a retiré `auto_link`, qui transformait URL et adresses e-mail en liens.

## Ce que ça fait vraiment
Convertit URL et e-mails en liens HTML, au choix l'un, l'autre ou les deux.
Assainit la sortie par défaut.
Accepte des attributs HTML et un bloc pour raccourcir le texte des liens.

## Comment c'est branché
```mermaid
flowchart TD
  M["rails_autolink.rb"] --> H["helpers.rb"]
  G["gemspec"] --> M
  G --> V["version.rb"]
  R["Rakefile"] --> T["test_rails_autolink.rb"]
  T --> H
```

## Essayer
```ruby
gem 'rails_autolink'
```
```bash
bundle install
```

## Coût et pièges
Besoin réel : Ruby et Rails supérieur à 3.1. `:sanitize => false` ouvre la porte aux injections de scripts. Dernier push en 2023.

## Ce que ce n'est pas
Pas un parseur Markdown ni un outil d'assainissement général. Aucune utilité hors Rails.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : utilitaire Rails, hors de ton domaine Python et data.

