---
schema: 1
depot: omacom/omarchy-site
source_readme_sha: 92ae2df1cf2bd352
ecrite_le: 2026-12-22
nature: doc
deploiement: npm
prerequis: [Node, version de Python]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# omacom/omarchy-site

> **Site web** du système Linux Omarchy, pour ceux qui éditent ses pages ou proposent des thèmes.

## Le problème
Un site multilingue avec manuel, actualités et thèmes communautaires doit se construire et se vérifier automatiquement.

## Ce que ça fait vraiment
Génère un site statique Astro à partir de contenus HTML et Markdown.
Vérifie la parité des URL entre versions.
Produit des cartes sociales en 51 langues et 22 thèmes.
Traduit ensuite les textes manquants par un modèle en CI.

## Comment c'est branché
```mermaid
flowchart TD
  CON["content/"] --> BIN["bin/build-news"]
  MAN["manual/"] --> BIN
  BIN --> DAT["src/data"]
  DAT --> COMP["src/components"]
  I18N["src/i18n"] --> COMP
  COMP --> AST["astro.config.mjs"]
  AST --> WR["wrangler.jsonc"]
```

## Essayer
```bash
npm ci
npm run dev
npm run build
npm test
```

## Coût et pièges
Node 24 et Python 3.13 requis. Aucune licence déclarée.
Une proposition de thème sans capture n'est pas fusionnée.

## Ce que ce n'est pas
Pas le système Omarchy lui-même.
Les plugins sont listés dans un autre dépôt.

## Alternatives
- omacom/omarchy : le système lui-même, si c'est la distribution qui t'intéresse.

## Pour toi
Ignorer : code d'un site vitrine ; seul le pipeline de traduction automatique mérite un regard.

