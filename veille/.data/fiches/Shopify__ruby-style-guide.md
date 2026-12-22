---
schema: 1
depot: Shopify/ruby-style-guide
source_readme_sha: abb68a4cbe26bbc4
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# Shopify/ruby-style-guide

> **Guide de style** Ruby de Shopify, avec une configuration RuboCop partagée pour l'appliquer.

## Le problème
Sans convention commune, les revues de code Ruby s'enlisent dans des débats de forme.

## Ce que ça fait vraiment
Énonce des règles de mise en page, syntaxe, nommage, exceptions, collections et tests, avec exemples bons et mauvais.
La gem `rubocop-shopify` charge la configuration `rubocop.yml` et deux cops maison testés.
Le guide s'appuie largement sur celui de Bozhidar Batsov.

## Comment c'est branché
```mermaid
flowchart TD
  RD["README.md"] --> LAY["_layouts/default.html"]
  RB["lib/rubocop-shopify.rb"] --> PLG["plugin.rb"]
  PLG --> DEF["config/default.yml"]
  YML["rubocop.yml"] --> DEF
  PLG --> C1["no_return_in_memoization.rb"]
  TC["test/config_test.rb"] --> YML
```

## Essayer
```bash
gem "rubocop-shopify", require: false
```
À placer dans le `Gemfile`, puis ajouter `inherit_gem: rubocop-shopify: rubocop.yml` à la configuration RuboCop.

## Coût et pièges
Gratuit. Demande un projet Ruby avec RuboCop. Les réglages `Include` et `Exclude` sont fusionnés avec les défauts de RuboCop.

## Ce que ce n'est pas
Pas un guide Rails complet ni un standard officiel Ruby. Ce sont les choix de Shopify, parfois à contre-courant, comme la préférence pour les tableaux littéraux plutôt que `%w`.

## Alternatives
- rubocop-hq/ruby-style-guide : le guide communautaire dont celui-ci est adapté.

## Pour toi
Ignorer : utile seulement si tu écris du Ruby, ce qui est rare en data et IA.

