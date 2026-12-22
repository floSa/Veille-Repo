---
schema: 1
depot: w3c/wai-website
source_readme_sha: 95c4078ed7316d00
ecrite_le: 2026-12-22
nature: doc
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence à vérifier]
verdict: ignorer
---

# w3c/wai-website

> **Source du site** d'accessibilité du W3C, pour ceux qui rédigent ou corrigent ses contenus.

## Le problème
Les ressources d'accessibilité doivent être publiées, relues et corrigées à plusieurs.

## Ce que ça fait vraiment
Génère le site avec Jekyll à partir de Markdown dans `pages/` et `collections/`.
Alimente les gabarits avec des données YAML et un plugin Ruby.
Déploie et prévisualise par Netlify.

## Comment c'est branché
```mermaid
flowchart TD
  PAGES["pages/"] --> LAY["_layouts"]
  COLL["collections/"] --> LAY
  LAY --> INC["_includes"]
  DATA["_data/standards.yml"] --> INC
  PLUG["_plugins/minutes-plugin.rb"] --> DATA
  CFG["_config.yml"] --> NET["netlify.toml"]
```

## Essayer
```bash
bundle install
git submodule update --init --recursive
bundle exec jekyll serve
```

## Coût et pièges
Ruby 3.4.8 ou plus et Bundler ; thème et plugin viennent de gems séparées.
Vérifier la licence avant de réutiliser le contenu.

## Ce que ce n'est pas
Pas un outil d'audit d'accessibilité.
C'est le contenu et le build d'un site.

## Alternatives
Aucune citée dans le README.

## Pour toi
Ignorer : le site publié suffit pour consulter les recommandations, le dépôt ne sert qu'à contribuer.

