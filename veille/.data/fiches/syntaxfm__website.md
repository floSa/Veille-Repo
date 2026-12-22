---
schema: 1
depot: syntaxfm/website
source_readme_sha: b4812e09fa3533a0
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [Node, service tiers, clé d'API]
cout: clé d'API à ta charge
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# syntaxfm/website

> **Le code du site du podcast Syntax.fm, pour développeurs web curieux.**

## Le problème
Publier un podcast avec épisodes, notes et administration demande un site sur mesure.

## Ce que ça fait vraiment
Site SvelteKit dont les épisodes sont des fichiers markdown dans `/shows`.
Base MySQL, tâches planifiées et webhooks.
Notes d'épisodes générées par IA via OpenRouter.
Connexion GitHub, transcription Deepgram.

## Comment c'est branché
```mermaid
flowchart TD
  R["src/routes"] --> L["src/lib"]
  R --> S["src/server"]
  W["workers/scheduled_jobs.ts"] --> S
  S --> D["drizzle"]
  SH["shows"] --> SC["scripts"]
  SC --> D
```

## Essayer
```bash
pnpm install
pnpm preheat
docker compose up
pnpm dev
```

## Coût et pièges
Node 22.17+, MySQL ; clés OpenRouter, Deepgram, YouTube et autres à fournir selon les fonctions.

## Ce que ce n'est pas
Ce n'est pas un moteur de podcast générique prêt à réutiliser.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, sauf pour lire comment sont branchées des notes d'épisodes générées par modèle.

