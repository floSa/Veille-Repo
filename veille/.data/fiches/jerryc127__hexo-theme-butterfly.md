---
schema: 1
depot: jerryc127/hexo-theme-butterfly
source_readme_sha: e4950060f11cbad4
ecrite_le: 2026-12-22
nature: extension
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: ignorer
---

# jerryc127/hexo-theme-butterfly

> **Thème à cartes pour blogs Hexo, avec recherche, commentaires, mode sombre et statistiques.**

## Le problème
Le thème par défaut d'un blog statique manque de recherche, de sommaire et de commentaires, qu'il faut câbler un à un.

## Ce que ça fait vraiment
Fournit des gabarits Pug et des styles Stylus : mise en page à deux colonnes, sommaire, formules Mathjax ou Katex, diagrammes Mermaid, recherche Algolia ou locale, plusieurs systèmes de commentaires et d'analyse d'audience.

## Comment c'est branché
```mermaid
flowchart TD
  cfg["_config.yml"] --> init["scripts/events/init.js"]
  init --> helpers["scripts/helpers"]
  helpers --> idx["layout/index.pug"]
  tags["scripts/tag"] --> idx
  idx --> inc["layout/includes"]
  inc --> css["source/css"]
  inc --> js["source/js/main.js"]
```

## Essayer
```bash
git clone -b master https://github.com/jerryc127/hexo-theme-butterfly.git themes/butterfly
npm install hexo-renderer-pug hexo-renderer-stylus --save
```

## Coût et pièges
Gratuit. L'installation npm exige Hexo 5.0.0 ou plus. Les services optionnels (Algolia, chat, publicité, analyse) ont leurs propres comptes et conditions.

## Ce que ce n'est pas
Pas un générateur de site : il faut Hexo. La profusion d'options alourdit la configuration.

## Alternatives
- hexo-theme-melody : thème dont celui-ci est dérivé.

## Pour toi
À ignorer sauf si tu tiens déjà un blog Hexo : rien pour la data ou l'IA.

