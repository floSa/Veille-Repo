---
schema: 1
depot: freqtrade/frequi
source_readme_sha: ec7d303b01900360
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [Docker, service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# freqtrade/frequi

> Interface web du robot de trading Freqtrade, pour suivre trades, graphiques et backtests.

## Le problème
Piloter un robot de trading en ligne de commande rend le suivi des positions et la lecture des backtests pénibles.

## Ce que ça fait vraiment
Application Vue avec Nuxt UI qui interroge l'API REST de Freqtrade. Elle affiche tableau de bord, trades, chandeliers et résultats de backtest. Depuis la version 2021.2, elle est déjà intégrée à Freqtrade ; l'installation séparée ne sert qu'à la modifier ou à l'héberger à part.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["src/main.ts"] --> APP["src/App.vue"]
  APP --> R["src/router/index.ts"]
  R --> DASH["pages/dashboard.vue"]
  DASH --> WRAP["stores/ftbotwrapper.ts"]
  WRAP --> FTB["stores/ftbot.ts"]
  FTB --> API["composables/api.ts"]
  R --> GRAPH["pages/graph.vue"]
  GRAPH --> CC["CandleChart.vue"]
```

## Essayer
```bash
docker compose up -d
pnpm install
pnpm run dev
```

## Coût et pièges
Gratuit, GPL-3.0. Il faut un bot Freqtrade déjà configuré avec son API activée, et régler le CORS. Le conteneur écoute sur le port 3000.

## Ce que ce n'est pas
Ce n'est pas un robot de trading : sans Freqtrade, l'interface n'affiche rien. Elle ne fournit aucune stratégie.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf si tu fais déjà tourner Freqtrade, auquel cas l'interface est incluse.

