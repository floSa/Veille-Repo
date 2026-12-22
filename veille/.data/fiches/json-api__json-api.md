---
schema: 1
depot: json-api/json-api
source_readme_sha: 6c909cb0e6a820c7
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [matière insuffisante]
verdict: surveiller
---

# json-api/json-api

> **Code source du site de la spécification JSON:API, pour concevoir des API en JSON.**

## Le problème
Sans convention, chaque API JSON réinvente la structure de ses réponses.

## Ce que ça fait vraiment
Publie la spécification du type `application/vnd.api+json` sur jsonapi.org.
Contient plusieurs versions en Markdown, des schémas de validation et des extensions.
Le site est construit avec Jekyll et publié par GitHub Pages.

## Comment c'est branché
```mermaid
flowchart TD
  f11["_format/1.1/index.md"] --> ns["normative-statements.json"]
  extd["extensions"] --> f11
  sch["_schemas/1.0/schema.json"] --> val["validator.js"]
  cfg["_config.yml"] --> lay["_layouts/page.html"]
  lay --> f11
```

## Essayer
```bash
bundle
bundle exec rake preview:browser
```

## Coût et pièges
Gratuit, sous CC0-1.0. Ruby et Bundler ne servent qu'à prévisualiser le site.

## Ce que ce n'est pas
Pas une bibliothèque serveur ou client.
Le README, ancien sur certains points, dit la norme encore en développement.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À consulter quand tu dois fixer le format d'une API qui sert des données ou des prédictions.

