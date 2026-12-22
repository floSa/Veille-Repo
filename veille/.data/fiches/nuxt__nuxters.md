---
schema: 1
depot: nuxt/nuxters
source_readme_sha: d31c1dd03ce5b17f
ecrite_le: 2026-12-22
nature: outil
deploiement: npm
prerequis: [Node, clé d'API]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# nuxt/nuxters

> **Collecte les contributions GitHub à Nuxt et publie un classement en fichiers JSON.**

## Le problème
Les contributions à l'écosystème Nuxt sont éparpillées entre dépôts et traductions.
Les reconnaître à la main n'est pas tenable.

## Ce que ça fait vraiment
`collect-contributors.ts` agrège PR, issues, commentaires et traductions.
Les contributions au dépôt principal comptent double ; un objet `core` explique le score.
Écrit un JSON par période et `profiles.json` dans `public/`, rafraîchis chaque nuit.

## Comment c'est branché
```mermaid
flowchart TD
  P["package.json"] --> A["collect-contributors.ts"]
  A --> B["utils/countries.ts"]
  A --> C["utils/translations.ts"]
  A --> D["public/contributors.json"]
  A --> G["public/profiles.json"]
  D --> H["vercel.json"]
```

## Essayer
```bash
pnpm install
pnpm collect:contributors
COLLECT_REPOS=nuxt/docs,nuxt/nuxters CONTRIBUTORS_OUTPUT_DIR=/tmp/nuxters pnpm collect:contributors
```

## Coût et pièges
Un jeton GitHub (`NUXT_GITHUB_TOKEN`) en lecture est requis, et l'API a un quota.
Les profils publient des noms, réseaux et pays : à traiter avec soin.

## Ce que ce n'est pas
Pas le site de classement, qui vit sur nuxt.com/nuxters.
L'ancien site Vercel ne fait que rediriger et servir les fichiers JSON.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : spécifique à Nuxt, mais le score explicable peut inspirer un tableau de contributions interne.

