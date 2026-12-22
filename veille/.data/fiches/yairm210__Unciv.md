---
schema: 1
depot: yairm210/Unciv
source_readme_sha: 47b2b5fcbb19d79f
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# yairm210/Unciv

> **Remake libre de Civilization V** pour Android et ordinateur, léger et modifiable.

## Le problème
Le jeu d'origine est payant, lourd et peu ouvert aux modifications profondes.

## Ce que ça fait vraiment
Un jeu de stratégie 4X écrit avec LibGDX, qui vise à reproduire les mécaniques de Civ V.
La logique est dans un module commun, avec des couches Android et desktop et un serveur multijoueur.
Les règles sont pilotées par des fichiers JSON, ce qui sert les mods.
Il tourne aussi dans Docker, accessible par navigateur via VNC.

## Comment c'est branché
```mermaid
flowchart TD
  android["Android App Layer"] --> logic["Logic & Simulation"]
  desktop["Desktop App Layer"] --> logic
  logic --> models["Data Models"]
  json["JSON Parsers / Mod Support"] --> models
  android --> server["Server Multiplayer Engine"]
  desktop --> server
```

## Essayer
```bash
docker run -d -p 6901:6901 -p 5901:5901 ghcr.io/yairm210/unciv
brew update && brew install unciv
java -jar Unciv.jar
```

## Coût et pièges
Gratuit. Le jar demande Java et devient vite périmé ; préférer les gestionnaires de paquets.
L'image Docker expose VNC avec le mot de passe `headless` : ne pas la publier sur un réseau ouvert.

## Ce que ce n'est pas
Pas de graphismes ni de bande son comparables au jeu d'origine.
Aucune fonction absente de Civ V dans le jeu de base, pas d'iOS ni de Steam.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer : c'est un jeu ; seul un projet d'agent jouant à un 4X y trouverait un terrain, et le README ne propose aucune API pour cela.

