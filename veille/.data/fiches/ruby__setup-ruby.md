---
schema: 1
depot: ruby/setup-ruby
source_readme_sha: 5e91331a2afefc55
ecrite_le: 2026-12-22
nature: extension
deploiement: rien à installer
prerequis: [compte à créer]
cout: freemium
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# ruby/setup-ruby

> **Action** GitHub qui installe un Ruby précompilé dans un workflow, pour projets Ruby.

## Le problème
Compiler Ruby et installer les gems à chaque exécution de CI prend du temps.

## Ce que ça fait vraiment
Télécharge un Ruby précompilé (MRI, JRuby, TruffleRuby) et l'ajoute au PATH, en environ cinq secondes.
Avec `bundler-cache: true`, lance `bundle install` et met les gems en cache.
Gère les versions de RubyGems et Bundler, Linux, macOS et Windows.

## Comment c'est branché
```mermaid
flowchart TD
  AY["action.yml"] --> IX["index.js"]
  IX --> RB["ruby-builder.js"]
  IX --> WI["windows.js"]
  RB --> RV["ruby-builder-versions.json"]
  IX --> RG["rubygems.js"]
  IX --> BU["bundler.js"]
```

## Essayer
Aucune commande shell : ajouter `uses: ruby/setup-ruby@v1` avec `ruby-version` et `bundler-cache: true` dans un workflow.

## Coût et pièges
Gratuite ; les minutes GitHub Actions suivent les quotas du compte. Épingler un commit fige les versions de Ruby disponibles. Les runners auto-hébergés demandent un environnement proche de ceux de GitHub.

## Ce que ce n'est pas
Pas un gestionnaire de versions Ruby pour ton poste.
Elle ne sert qu'en CI GitHub Actions.

## Alternatives
Aucune nommée comme concurrente ; l'ancien `eregon/use-ruby-action` est remplacé.

## Pour toi
À ignorer sauf si une de tes chaînes contient du Ruby : pour du Python ou de l'IA, cette action n'a pas d'usage.

