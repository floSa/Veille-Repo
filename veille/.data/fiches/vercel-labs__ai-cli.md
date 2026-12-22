---
schema: 1
depot: vercel-labs/ai-cli
source_readme_sha: 9f9b021caf30f4c3
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: entreprise
alertes: [licence non déclarée, matière insuffisante]
verdict: surveiller
---

# vercel-labs/ai-cli

> **Outil en ligne de commande** lié à l'IA, publié par Vercel Labs et peu documenté ici.

## Le problème
Non documenté : le README fourni se réduit à un renvoi vers `packages/ai-cli/README.md`.

## Ce que ça fait vraiment
Monorepo Turborepo dont le cœur est `packages/ai-cli`, avec un site Next.js dans `apps/web`. Un skill dans `skills/ai-cli` décrit l'outil aux agents de code. Les fonctions de la commande ne sont pas connues.

## Comment c'est branché
```mermaid
flowchart TD
  R2["package.json"] --> R1["turbo.json"]
  R1 --> P1["packages/ai-cli"]
  R1 --> W1["apps/web"]
  P2["packages/typescript-config"] --> P1
  K1["skills/ai-cli"] --> P1
  K2[".agents/skills"] --> K1
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Coût et clés nécessaires non documentés. Aucune licence déclarée, donc pas de droit de réutilisation explicite.

## Ce que ce n'est pas
On ne peut pas dire ce que l'outil fait réellement à partir de ces éléments : lire le README du paquet avant tout usage.

## Alternatives
Aucune citée dans le README.

## Pour toi
À surveiller seulement, le temps de lire le README du paquet, faute de matière et de licence.

