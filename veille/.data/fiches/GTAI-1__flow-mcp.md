---
schema: 1
depot: GTAI-1/flow-mcp
source_readme_sha: 61d35ddf3cdb421c
ecrite_le: 2026-12-19
nature: outil
deploiement: compilation
prerequis: [Node, service tiers, compte à créer]
cout: freemium
maturite: expérimental
gouvernance: une personne
alertes: [dépend d'un SaaS]
verdict: surveiller
---

# GTAI-1/flow-mcp

> Serveur MCP qui pilote Google Flow via Chrome pour générer images et vidéos depuis Claude ou Codex.

## Le problème
Google Flow se commande à la main dans le navigateur ; l'API vidéo payante à l'usage coûte plus cher que les crédits gratuits du compte.

## Ce que ça fait vraiment
Programme local qui ouvre son propre Chrome, se connecte avec ta session et clique sur les vrais boutons de Flow via le protocole DevTools. Outils MCP pour générer, prolonger, télécharger et monter des plans, créer des personnages, narrer (Kokoro local) et sous-titrer (whisper.cpp). Un panneau local `npm run studio` double l'interface.

## Comment c'est branché
```mermaid
flowchart LR
  A[Claude / Codex] -->|stdio| B[flow-mcp dist/index.js]
  B -->|Chrome DevTools Protocol| C[Chrome profil dédié]
  C --> D[Google Flow]
  B --> E[FFmpeg / whisper.cpp]
  B --> F[Studio 127.0.0.1:8787]
```

## Essayer
```bash
git clone https://github.com/GTAI-1/flow-mcp.git
cd flow-mcp
npm install
npm run build
npm run login
claude mcp add --scope user flow -- node /absolute/path/to/flow-mcp/dist/index.js
```

## Coût et pièges
Node 22+, Chrome, compte Google. 50 crédits gratuits par jour ; les plans payants en ajoutent. Un plafond `max_credits` (25 par défaut) protège la facture. Écran allumé obligatoire.

## Ce que ce n'est pas
Pas une API : il automatise l'interface et peut casser si Flow change. Windows pas testé sur un vrai PC, Codex et Antigravity non essayés. ChatGPT ne peut pas l'utiliser.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : utile si tu produis de la vidéo générative avec Claude, mais fragile par construction, car il dépend du site de Google.

