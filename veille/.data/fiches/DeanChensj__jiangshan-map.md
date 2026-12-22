---
schema: 1
depot: DeanChensj/jiangshan-map
source_readme_sha: cda88dd0d2be63f8
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: surveiller
---

# DeanChensj/jiangshan-map

> **Atlas historique interactif de Chine** à frise chronologique, pour curieux d'histoire et agents IA.

## Le problème
Situer sur une carte moderne les lieux et frontières de l'histoire chinoise demande plusieurs atlas.

## Ce que ça fait vraiment
Affiche territoires, villes, cols et événements sur 18 périodes, de 403 av. J.-C. à nos jours.
Suit la vie de personnages historiques étape par étape et propose un quiz de placement.
Expose un serveur MCP local (`scripts/mcp_server.js`, trois outils), un skill pour agents et une API `window.atlasAPI`.
Exporte des GeoJSON pour 403 av. J.-C. à 1948.

## Comment c'est branché
```mermaid
flowchart TD
  SRC["data/sources"] --> BA["scripts/build_atlas.js"]
  BA --> ATL["data/atlas GeoJSON"]
  HTML["index.html"] --> APP["js/app.js"]
  APP --> API["js/atlas_api.js"]
  API --> ATL
  APP --> WRK["workers/feedback"]
```

## Essayer
```bash
git clone https://github.com/DeanChensj/jiangshan-map.git
cd jiangshan-map
python3 -m http.server 8000
docker compose up -d --build
```

## Coût et pièges
Aucune dépendance ni clé. Les données et le code sont sous GPL-3.0.
Les frontières sont des approximations, le README le dit.

## Ce que ce n'est pas
Pas une source académique de référence.
Le GeoJSON ne couvre ni les années après 1948 ni la couche des provinces modernes.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : l'exposition d'un jeu de données géo-temporelles via MCP, skill et URL à deux paramètres est un bon modèle à réutiliser.

