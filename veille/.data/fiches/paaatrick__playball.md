---
schema: 1
depot: paaatrick/playball
source_readme_sha: 40b74000b03862b2
ecrite_le: 2026-12-22
nature: outil
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: ignorer
---

# paaatrick/playball

> **Client terminal** pour suivre les matchs de baseball MLB en direct, discrètement.

## Le problème
Les interfaces officielles sont graphiques et voyantes.
On veut parfois garder un œil sur un match depuis un terminal.

## Ce que ça fait vraiment
Il affiche calendrier, classements et déroulé des actions en direct, pilotés au clavier.
Couleurs, équipes favorites, titre du terminal et décalage du direct se règlent avec `playball config`.
La World Baseball Classic est aussi proposée.

## Comment c'est branché
```mermaid
flowchart TD
  BIN["bin/playball.js"] --> CLI["src/cli.js"]
  CLI --> MAIN["src/main.js"]
  CLI --> CFG["src/config.js"]
  MAIN --> STORE["src/store/index.js"]
  STORE --> GAMES["src/features/games.js"]
  MAIN --> APP["src/components/App.jsx"]
  APP --> LIVE["src/components/LiveGame.jsx"]
```

## Essayer
```bash
npx playball
npm install -g playball
docker run -it --rm paaatrick0/playball
```

## Coût et pièges
Gratuit, avec Node ou Docker. Sous Docker, l'heure est celle de l'Est des États-Unis sauf si `TZ` est défini.

## Ce que ce n'est pas
Pas un flux vidéo ni audio. Uniquement MLB et World Baseball Classic.

## Alternatives
Aucune citée dans le README en dehors des services officiels MLB.

## Pour toi
À ignorer sur le plan data, sauf comme exemple court d'interface terminal avec React et Ink si tu en construis une.

