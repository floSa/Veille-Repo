---
schema: 1
depot: maccman/sprockets-commonjs
source_readme_sha: 9a0d55f1a843db01
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, dernier commit ancien, mainteneur unique]
verdict: ignorer
---

# maccman/sprockets-commonjs

> **Gem Ruby ajoutant les modules CommonJS à Sprockets, pour les applications Rails.**

## Le problème
Sprockets concatène du JavaScript sans encapsulation ni imports explicites.

## Ce que ça fait vraiment
Les fichiers `.module.js` sont enveloppés dans un `require.define`.
`commonjs.js` doit être chargé avant les modules.
Les appels `require()` ne sont pas analysés : il faut aussi déclarer les dépendances à Sprockets.

## Comment c'est branché
```mermaid
flowchart TD
  C["gemspec"] --> A["sprockets-commonjs.rb"]
  A --> B["commonjs.rb"]
  G["index.html"] --> D["application.js"]
  D --> E["user.module.js"]
  D --> F["program.cjs.js"]
  B --> E
```

## Essayer
Aucune commande shell documentée : ajouter `gem 'sprockets-commonjs'` au `Gemfile`.

## Coût et pièges
Gratuit, mais aucune licence déclarée. Besoin de Ruby.
Aucun push depuis 2017.

## Ce que ce n'est pas
Pas un bundler : aucune résolution automatique du graphe de dépendances.
Pas adapté aux outils JavaScript actuels.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : outil Rails ancien et sans licence, sans rapport avec la donnée.

