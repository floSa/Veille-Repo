---
schema: 1
depot: vuejs-translations/docs-fr
source_readme_sha: 7e84deaaab35ee1a
ecrite_le: 2026-12-22
nature: doc
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# vuejs-translations/docs-fr

> **Traduction française de la documentation vuejs.org**, fork de vuejs/docs, pour les traducteurs.

## Le problème
La documentation officielle en anglais freine une partie des développeurs francophones.
Traduire chacun de son côté disperse les efforts.

## Ce que ça fait vraiment
Centralise la traduction, avec un guide de contribution et des bonnes pratiques.
Le contenu est en Markdown dans src : guide, API, tutoriel et exemples.
VitePress assemble le site, avec les configurations Netlify et Vercel présentes.

## Comment c'est branché
```mermaid
flowchart TD
  G["src/guide"] --> CF[".vitepress/config.ts"]
  A["src/api"] --> CF
  T["src/tutorial"] --> CF
  EX["src/examples"] --> TH[".vitepress/theme"]
  CF --> TH
  CF --> DEP["netlify.toml et vercel.json"]
```

## Essayer
```bash
corepack enable
pnpm i
pnpm run dev
```

## Coût et pièges
Node v20 ou plus récent ; pnpm conseillé. Vérifier la licence avant de réutiliser des textes.

## Ce que ce n'est pas
Ce n'est pas le framework Vue.
Ce n'est pas la documentation officielle d'origine, qui est vuejs/docs.

## Alternatives
- vuejs/docs : la source en anglais, à préférer pour le contenu de référence.

## Pour toi
À ignorer sauf contribution à la traduction : pour apprendre Vue, le site publié suffit.

