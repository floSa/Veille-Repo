---
schema: 1
depot: Ale7208/Geometry-Dash-Webport
source_readme_sha: 68962f09fc6bbd4a
ecrite_le: 2026-12-22
nature: app
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence non déclarée]
verdict: ignorer
---

# Ale7208/Geometry-Dash-Webport

> **Portage navigateur non officiel** de Geometry Dash, jouable sans installation.

## Le problème
Jouer au jeu sur un appareil sans pouvoir l'installer.

## Ce que ça fait vraiment
`index.html` embarque le jeu ; un service worker met les fichiers en cache pour le hors ligne après un premier chargement. Des paramètres d'URL règlent résolution, proxy, sauvegarde et débogage.

## Comment c'est branché
```mermaid
flowchart TD
  DOC["README.md"] --> HTML["index.html"]
  HTML --> LOAD["premier chargement"]
  SW["sw.js"] --> CACHE["cache hors ligne"]
  LOAD --> CACHE
  CACHE --> PLAY["lancement du niveau"]
```

## Essayer
Aucune commande : ouvrir l'URL officielle indiquée dans le README ou `index.html`.

## Coût et pièges
Navigateur avec JSPI. Les niveaux en ligne passent par des serveurs proxy du projet ; des domaines imitateurs sont possibles.

## Ce que ce n'est pas
Ce n'est pas autorisé par RobTop Games, dont le jeu et les ressources restent la propriété ; aucune licence n'est déclarée.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : portage non autorisé d'un jeu commercial, risque juridique et aucun apport data ou IA.

