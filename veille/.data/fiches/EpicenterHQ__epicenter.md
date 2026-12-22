---
schema: 1
depot: EpicenterHQ/epicenter
source_readme_sha: 51131c9adbb0a20c
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: freemium
maturite: expérimental
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: surveiller
---

# EpicenterHQ/epicenter

> **Applications local-first** sur un document CRDT synchronisé, pour ceux qui veulent garder leurs données.

## Le problème
Synchroniser une base locale entre plusieurs appareils est difficile et pousse vers des services fermés.

## Ce que ça fait vraiment
Une base est un document Yjs rejoué en mémoire, à lecture synchrone, synchronisé par un Durable Object Cloudflare par compte et application. Monorepo avec notes, dictée Whispering, miroirs Gmail et QuickBooks en SQLite.

## Comment c'est branché
```mermaid
flowchart TD
  PKG["package.json"] --> CORE["packages/core"]
  CORE --> UI["packages/ui"]
  CORE --> AI["packages/ai"]
  UI --> WH["apps/whispering"]
  UI --> LAND["apps/landing"]
  CFG["biome.jsonc"] --> SCR["scripts"]
```

## Essayer
```bash
git clone https://github.com/EpicenterHQ/epicenter.git
cd epicenter
bun install
bun dev:honeycrisp
```

## Coût et pièges
Bun obligatoire, Rust pour les applications Tauri, Postgres et Infisical pour l'API. La synchronisation hébergée lit les données en clair côté serveur. Paquets sous AGPL-3.0.

## Ce que ce n'est pas
Pas un produit fini : plusieurs dossiers sont des prototypes, et les anciennes données ne sont pas migrées.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Surveiller : Whispering et l'approche fichiers locaux peuvent servir, mais l'architecture bouge encore beaucoup.

