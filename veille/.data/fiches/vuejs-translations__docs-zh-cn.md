---
schema: 1
depot: vuejs-translations/docs-zh-cn
source_readme_sha: 966097ff44b75105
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

# vuejs-translations/docs-zh-cn

> **Traduction chinoise** de la documentation officielle de Vue, pour les développeurs sinophones.

## Le problème
La documentation anglaise freine une partie des utilisateurs.

## Ce que ça fait vraiment
Miroir traduit, sans ajout ni coupe, construit avec VitePress.
Un script et un skill Claude aident à suivre la version anglaise.

## Comment c'est branché
```mermaid
flowchart TD
  SY["scripts/sync.js"] --> G["src/guide"]
  SK[".claude/skills"] --> G
  CFG["config.ts"] --> G
  CFG --> TH["theme/index.ts"]
  LINT[".zhlintrc"] --> API["src/api"]
```

## Essayer
```bash
pnpm i
pnpm run dev
corepack enable
```

## Coût et pièges
Node 20 ou plus. Certains paragraphes peuvent rester non traduits.

## Ce que ce n'est pas
Ce n'est pas un contenu original ni le framework Vue.

## Alternatives
Aucune citée ; le dépôt anglais reste la source.

## Pour toi
À ignorer si tu ne lis pas le chinois, car le contenu est le même que l'original.

