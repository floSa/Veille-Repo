---
schema: 1
depot: dembrandt/dembrandt
source_readme_sha: dca5976345a09748
ecrite_le: 2026-12-19
nature: outil
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# dembrandt/dembrandt

> CLI et serveur MCP qui extraient le design system d'un site, pour designers et développeurs front.

## Le problème
Reconstituer couleurs, typographies, espacements et ombres d'un site revient à fouiller le CSS à la main, sans pouvoir vérifier qu'une mise en production n'a pas fait dériver les tokens.

## Ce que ça fait vraiment
Playwright rend la page, Dembrandt lit les styles calculés dans le DOM et rend couleurs, typographie, espacements, bordures, ombres, mouvements, composants. Sorties : tokens W3C (DTCG), thème Tailwind v4, thème shadcn, DESIGN.md, rapport HTML, PDF. Un mode `--compare` échoue en CI quand les tokens dérivent. Un serveur MCP expose les mêmes extractions aux agents.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  A[URL du site] --> B[Playwright Chromium]
  B --> C[Styles calculés du DOM]
  C --> D[Analyse tokens et confiance]
  D --> E[Exports DTCG Tailwind shadcn]
  D --> F[Compare baseline en CI]
  D --> G[Serveur MCP]
```

## Essayer
```bash
npm install -g dembrandt
dembrandt dembrandt.com
dembrandt dembrandt.com --dtcg
claude mcp add --transport stdio dembrandt -- npx -y dembrandt mcp
```

## Coût et pièges
Gratuit. Node 20+ et un Chromium téléchargé au premier lancement (à installer à la main pour le serveur MCP). L'option `--key` envoie les extractions vers un compte de l'app bêta ; sans elle rien ne sort. Respecter les conditions d'usage des sites visés.

## Ce que ce n'est pas
Ne lit pas les sites en canvas ou WebGL, ne détecte pas le mode sombre sans option, ne voit pas les états qui demandent un chemin de pointeur ou un minuteur. Ce n'est pas un outil pour copier une identité de marque.

## Alternatives
Aucune alternative citée dans le README (dembrandt-skills est un complément).

## Pour toi
À surveiller : hors du cœur data / IA, mais le serveur MCP et la sortie DESIGN.md servent si tu construis des interfaces pour tes démos ou tableaux de bord.

