---
schema: 1
depot: hzm0321/real-time-fund
source_readme_sha: cb298a7a2414b1f3
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# hzm0321/real-time-fund

> **Application web chinoise** de suivi en direct des estimations de fonds et de leurs principales positions.

## Le problème
L'épargnant en fonds chinois ne voit la valeur officielle qu'après la clôture.
Suivre les dix plus grosses lignes et son portefeuille demande plusieurs sites.

## Ce que ça fait vraiment
Elle interroge en JSONP des interfaces publiques (Tiantian, Eastmoney, Tencent), affiche l'estimation, les positions, les gains, les transactions et les plans d'investissement.
L'état reste dans le `localStorage`, avec synchronisation facultative via Supabase et un CLI `jgb`.

## Comment c'est branché
```mermaid
flowchart TD
  main["page.jsx"] --> data["fund.js"]
  data --> src["interfaces publiques"]
  main --> sync["useSyncManager.js"]
  sync --> store["storageStore.js"]
  sync --> sb["Supabase"]
```

## Essayer
```bash
npm install
cp env.example .env.local
npm run dev
docker pull hzm0321/real-time-fund:latest
npm install -g @jigubao/cli
```

## Coût et pièges
Gratuit ; la synchronisation demande un projet Supabase, et l'OCR des captures une clé AINX.
Les données viennent d'interfaces publiques qui peuvent changer ou être en retard.

## Ce que ce n'est pas
Ce n'est pas un conseil en investissement, et les estimations ne sont pas les valeurs officielles.
L'interface et les sources visent le marché chinois.

## Alternatives
Non documenté : le README ne nomme aucun concurrent.

## Pour toi
À ignorer sauf si tu détiens des fonds chinois, car rien ici n'est réutilisable en data ou MLOps au-delà du JSONP vers des interfaces publiques.

