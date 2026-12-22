---
schema: 1
depot: highlightjs/highlight.js
source_readme_sha: e5b26532aedd7fa2
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: adopter
---

# highlightjs/highlight.js

> **Colorateur syntaxique JavaScript** pour navigateur et serveur, avec détection automatique du langage.

## Le problème
Du code affiché sans coloration se lit mal dans une doc ou une interface.
Annoter chaque bloc à la main est fastidieux.

## Ce que ça fait vraiment
Il colore des blocs `pre code` avec une grammaire par langage et devine le langage si la classe manque.
Il s'emploie depuis un CDN, un paquet npm, Node (CommonJS ou ES6) ou un Web Worker.
On peut n'enregistrer que les langages utiles pour alléger le bundle.

## Comment c'est branché
```mermaid
flowchart TD
  L["src/languages/"] --> H["src/highlight.js"]
  Lib["src/lib/"] --> H
  H --> B["tools/build.js"]
  S["src/styles/"] --> B
  B --> Br["build_browser.js"]
  B --> C["build_cdn.js"]
  T["test/markup et detect"] --> H
```

## Essayer
```bash
npm install highlight.js
node tools/build.js -t node
```

## Coût et pièges
Gratuit, sans dépendance de framework. Le paquet CDN ne contient pas tous les langages.
La version 11 a apporté des changements cassants. Ne pas lier directement le code source GitHub.

## Ce que ce n'est pas
Pas un éditeur de code ni un analyseur syntaxique complet.
La détection automatique peut se tromper : préciser la classe de langage.

## Alternatives
non documenté

## Pour toi
À adopter pour toute appli ou rapport web affichant du code ou des requêtes : intégration courte et imports sélectifs.

