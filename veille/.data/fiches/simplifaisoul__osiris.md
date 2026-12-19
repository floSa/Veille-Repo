---
schema: 1
depot: simplifaisoul/osiris
source_readme_sha: 2c505104bbb222d5
ecrite_le: 2026-12-19
nature: app
deploiement: docker
prerequis: [Docker, clé d'API]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# simplifaisoul/osiris

> Tableau de bord web de renseignement ouvert : vols, caméras, séismes, conflits et actualités sur une carte.

## Le problème
Les sources publiques de situation mondiale (trafic aérien, séismes, incendies, actualités) sont dispersées sur des sites distincts.

## Ce que ça fait vraiment
Une appli Next.js 16 avec carte MapLibre (WebGL) et 16 couches : vols OpenSky, séismes USGS, feux NASA, caméras publiques, 23 flux d'actualités, météo, CVE. S'y ajoutent des outils d'investigation (DNS, WHOIS, traçage de portefeuille crypto, recherche de sanctions OFAC) et un moteur de prévision « OI » avec ta propre clé de modèle, plus un serveur MCP. Un scanner de ports est aussi présent, via un backend externe.

## Comment c'est branché
```mermaid
flowchart TD
  UI["Client MapLibre GL"] --> API["Routes API Next.js"]
  API --> FL["/api/flights"]
  API --> EQ["/api/earthquakes"]
  API --> OS["/api/osint/*"]
  API --> OI["/api/oi et /api/mcp"]
  API --> EXT["OpenSky, USGS, NASA, NVD"]
```

## Essayer
```bash
git clone https://github.com/simplifaisoul/osiris.git
cd osiris
npm install
npm run dev
docker compose up -d
```

## Coût et pièges
Les flux de base n'ont pas besoin de clé ; quelques sources en ont (FIRMS, OpenSky, N2YO, AIS). Le module RECON renvoie 503 sans `SCANNER_URL`. La liste des zones de conflit est tenue à la main et non mesurée.

## Ce que ce n'est pas
Pas un outil de production malgré le qualificatif du README : agrégation de sources publiques, avec données possiblement inexactes. Le scanner n'est pas la fonction principale.

## Alternatives
Aucune alternative nommée dans le README (il cite Pythia et MiroFish comme inspirations).

## Pour toi
À surveiller : démo intéressante d'agrégation de flux ouverts et de MCP, mais à usage veille personnelle, pas un outil data de référence.

