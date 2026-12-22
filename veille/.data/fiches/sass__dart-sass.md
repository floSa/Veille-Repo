---
schema: 1
depot: sass/dart-sass
source_readme_sha: dd9aeacb6042744b
ecrite_le: 2026-12-22
nature: outil
deploiement: npm
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# sass/dart-sass

> **Implémentation de référence de Sass** en Dart, qui compile le SCSS en CSS.

## Le problème
Écrire de grandes feuilles CSS sans variables ni fonctions devient répétitif.

## Ce que ça fait vraiment
Compile SCSS et syntaxe indentée en CSS, en ligne de commande ou par API JavaScript et Dart.
S'installe par npm, Homebrew, Chocolatey, Scoop, archive autonome ou Docker.
Inclut un mode embarqué par stdin et une version navigateur.

## Comment c'est branché
```mermaid
flowchart TD
  CLI["bin/sass.dart"] --> SRC["lib/src"]
  LIB["lib/sass.dart"] --> SRC
  SRC --> AC["async_compile.dart"]
  NPM["package/"] --> LIB
  API["pkg/sass_api"] --> SRC
  GR["tool/grind.dart"] --> NPM
```

## Essayer
```bash
npm install -g sass
brew install sass/sass/sass
sass --embedded --version
```

## Coût et pièges
Gratuit. L'ancienne API JavaScript est dépréciée et disparaît en 2.0.0. `sass --embedded` n'existe pas via npm ; Jest demande une configuration spéciale.

## Ce que ce n'est pas
Pas Ruby Sass : quelques comportements diffèrent.
Pas un produit officiel Google.

## Alternatives
- sass/node-sass : ancienne implémentation, dont l'API héritée est reprise.

## Pour toi
À ignorer : outil de style front, utile seulement si tu maintiens une interface web.

