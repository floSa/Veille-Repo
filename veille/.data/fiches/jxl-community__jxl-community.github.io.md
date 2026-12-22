---
schema: 1
depot: jxl-community/jxl-community.github.io
source_readme_sha: 92a7ddfa7dc748ea
ecrite_le: 2026-12-22
nature: doc
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: surveiller
---

# jxl-community/jxl-community.github.io

> **Site communautaire JPEG XL** (jpegxl.info), avec démos et décodeur WebAssembly de repli.

## Le problème
Les navigateurs sans support natif n'affichent pas le JPEG XL, et le format est mal documenté.

## Ce que ça fait vraiment
Site statique Astro avec recherche Pagefind et annuaire de logiciels.
Un polyfill décode les `.jxl` que le navigateur refuse.
Une démo compare le rendu de cinq formats sur téléchargement partiel.

## Comment c'est branché
```mermaid
flowchart TD
  D["src/data"] --> P["src/pages"]
  C["src/components"] --> P
  W["tools/jxl-wasm"] --> R["public/resources"]
  R --> P
  I["public/ProgressiveDemoImages"] --> P
```

## Essayer
```bash
npm ci
npm run dev
npm run build
```

## Coût et pièges
Node 22.23.4 ou plus. Contenu sous CC-BY-4.0 : attribution requise.

## Ce que ce n'est pas
Pas l'implémentation de référence du format.
La démo WebP reste vide en lecture automatique.

## Alternatives
Non documenté.

## Pour toi
À surveiller comme source sur la compression d'images si tu stockes de gros jeux d'images ; le site n'est pas un outil.

