---
schema: 1
depot: tailwindlabs/tailwindcss
source_readme_sha: a7db79d5cd483c6f
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [matière insuffisante]
verdict: surveiller
---

# tailwindlabs/tailwindcss

> **Framework CSS utilitaire** pour composer des interfaces sur mesure directement dans le balisage.

## Le problème
Les feuilles de style écrites à la main grossissent et se maintiennent mal.

## Ce que ça fait vraiment
D'après le code : il scanne les fichiers du projet, extrait les classes utilisées et génère le CSS correspondant.
Des adaptateurs couvrent Vite, PostCSS, Webpack et Turbopack, et une CLI séparée migre les anciennes versions.
Le README tient en une phrase.

## Comment c'est branché
```mermaid
flowchart TD
  cli["CLI index.ts"] --> scanner["scanner/mod.rs"]
  scanner --> extractor["extractor/mod.rs"]
  extractor --> compiler["compile.ts"]
  compiler --> css["CSS généré"]
  vite["Vite adapter"] --> compiler
  upgrade["Upgrade CLI"] --> compiler
```

## Essayer
Aucune commande documentée dans le README : voir tailwindcss.com.

## Coût et pièges
Gratuit sous MIT. Une étape de build est nécessaire dans le projet web.

## Ce que ce n'est pas
Pas une bibliothèque de composants : aucun bouton tout fait. Les classes alourdissent le balisage.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
Sert uniquement si tu écris toi-même un front web ; sans cela, rien à suivre.

