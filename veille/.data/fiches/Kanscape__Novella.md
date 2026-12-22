---
schema: 1
depot: Kanscape/Novella
source_readme_sha: 15299710a4420702
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [Node, service tiers]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence copyleft, archivé, matière insuffisante]
verdict: ignorer
---

# Kanscape/Novella

> **Client iOS non officiel** d'une plateforme de romans légers, en React Native.

## Le problème
Lire le service sur mobile sans application native. Le README n'explique pas davantage.

## Ce que ça fait vraiment
Monorepo pnpm : application Expo pour iOS, paquets de client API, cœur et moteur de lecture indépendants de la plateforme, modules Swift pour le lecteur Readium. L'ancienne version Flutter est sur une branche d'archive.

## Comment c'est branché
```mermaid
flowchart TD
  L["_layout.tsx"] --> R["reader-screen.tsx"]
  R --> H["use-reader-chapter.ts"]
  H --> C["services/client.ts"]
  C --> API["packages/api-client"]
  H --> ENG["packages/reader-engine"]
  R --> RD["NovellaReadiumView.swift"]
```

## Essayer
Aucune commande documentée ; le README renvoie à CONTRIBUTING.md (Expo Development Build).

## Coût et pièges
Gratuit, AGPL-3.0 avec conditions additionnelles et règles sur la marque. Il faut l'environnement iOS et Node.

## Ce que ce n'est pas
Ce n'est pas un projet maintenu : le dépôt est archivé. Il ne fournit pas non plus les romans.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : dépôt archivé et application de lecture sans rapport avec votre métier.

