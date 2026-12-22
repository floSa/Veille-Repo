---
schema: 1
depot: sveltejs/svelte.dev
source_readme_sha: 5a69f819f7914df4
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# sveltejs/svelte.dev

> **Dépôt du site officiel de Svelte et des paquets dont il dépend, pour ses contributeurs.**

## Le problème
La documentation de plusieurs projets Svelte doit être réunie sur un seul site avec tutoriel, blog et bac à sable.

## Ce que ça fait vraiment
Monorepo contenant l'application `apps/svelte.dev` et les paquets site-kit, REPL, logos, icônes et gzip. La documentation est synchronisée depuis les dépôts svelte, kit, cli et ai-tools ; tutoriel, blog et exemples sont maintenus ici.

## Comment c'est branché
```mermaid
flowchart TD
  WS["pnpm-workspace.yaml"] --> SITE["apps/svelte.dev"]
  SITE --> KIT["packages/site-kit"]
  SITE --> REPL["packages/repl"]
  KIT --> LOGOS["packages/logos"]
  KIT --> ICONS["packages/icons"]
  REPL --> GZIP["packages/gzip"]
```

## Essayer
```bash
pnpm install
cd apps/svelte.dev
pnpm sync-docs -p
pnpm run dev
```

## Coût et pièges
Gratuit. Les pages de `content/docs` viennent d'autres dépôts : les corriger ici serait perdu. Aucune licence déclarée au catalogue.

## Ce que ce n'est pas
Ce n'est pas le framework Svelte lui-même. Ce n'est pas un gabarit de site de documentation prêt à réutiliser.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer, sauf contribution à la doc Svelte, car c'est l'infrastructure d'un site et non un outil pour un flux data.

