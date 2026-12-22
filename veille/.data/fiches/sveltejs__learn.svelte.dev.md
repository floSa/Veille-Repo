---
schema: 1
depot: sveltejs/learn.svelte.dev
source_readme_sha: 7616eea98f431c49
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [archivé, dernier commit ancien]
verdict: ignorer
---

# sveltejs/learn.svelte.dev

> **Ancien tutoriel interactif de Svelte et SvelteKit, désormais archivé.**

## Le problème
Apprendre un framework front sans environnement prêt freine les débutants.
Le tutoriel fournissait éditeur, aperçu et exercices dans le navigateur.

## Ce que ça fait vraiment
Les leçons sont des dossiers de `content` avec un état initial et une solution.
Des routes SvelteKit les affichent.
Un script prépare le paquet commun qui exécute les exemples.

## Comment c'est branché
```mermaid
flowchart TD
  C1["content/tutorial"] --> S1["src/routes"]
  S2["src/lib/utils.js"] --> S1
  S3["src/hooks.server.js"] --> S1
  T1["create-common-bundle"] --> S1
  T2["tests Playwright"] --> S1
```

## Essayer
```bash
node scripts/create-common-bundle
pnpm dev
```

## Coût et pièges
Gratuit ; Node et pnpm requis.
Dépôt archivé, sans mise à jour depuis 2024.

## Ce que ce n'est pas
Pas la documentation à jour de Svelte.
Pas un moteur de tutoriel générique maintenu.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : archivé et centré sur le front, il ne sert qu'à voir comment bâtir un tutoriel interactif.

