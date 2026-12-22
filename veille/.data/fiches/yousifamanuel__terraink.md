---
schema: 1
depot: yousifamanuel/terraink
source_readme_sha: e5d87c3beec10238
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [service tiers]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence à vérifier, licence copyleft, mainteneur unique]
verdict: surveiller
---

# yousifamanuel/terraink

> **Générateur d'affiches de cartes de villes** à partir d'OpenStreetMap, avec export imprimable.

## Le problème
Produire une carte stylisée et imprimable demande normalement un outil SIG et du graphisme.

## Ce que ça fait vraiment
Cherche une ville ou des coordonnées via Nominatim.
Applique un thème et des styles par couche avec MapLibre.
Exporte en PNG, PDF ou SVG par calques.
Se déploie avec Docker derrière nginx.

## Comment c'est branché
```mermaid
flowchart TD
  APP["src/App.tsx"] --> RED["posterReducer.ts"]
  LOC["nominatimAdapter.ts"] --> MAP["maplibreStyle.ts"]
  RED --> MAP
  RED --> CAN["renderer/canvas.ts"]
  CAN --> PNG["pngExporter.ts"]
  CAN --> PDF["pdfExporter.ts"]
```

## Essayer
```bash
bun install
bun run dev
docker compose up -d --build
```

## Coût et pièges
AGPL-3.0 d'après le README, avec marque déposée en cours ; tuiles et géocodage viennent de services publics tiers.
Attribution OpenStreetMap requise.

## Ce que ce n'est pas
Pas un outil d'analyse spatiale.
Encore en développement.

## Alternatives
- MapToPoster (Ankur Gupta) : projet d'inspiration sous MIT, cité dans le README.

## Pour toi
À surveiller : peut servir à illustrer des données géographiques, mais l'AGPL bloque l'intégration dans un produit fermé.

