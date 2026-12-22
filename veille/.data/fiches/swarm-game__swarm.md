---
schema: 1
depot: swarm-game/swarm
source_readme_sha: 1c708fb587e93d46
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# swarm-game/swarm

> **Jeu 2D** où l'on programme des robots pour récolter des ressources, écrit en Haskell.

## Le problème
Apprendre à programmer par l'expérimentation demande un terrain de jeu avec des objectifs progressifs.

## Ce que ça fait vraiment
On écrit des programmes dans un langage propre au jeu pour explorer un monde et construire des robots plus capables. Les scénarios sont décrits en YAML. Le code comprend une interface terminal, une interface web et un serveur de tournoi.

## Comment c'est branché
```mermaid
flowchart TD
  UT["swarm-util"] --> SC["swarm-scenario"]
  DATA["Scénarios YAML"] --> SC
  SC --> EN["swarm-engine"]
  SC --> LA["swarm-lang"]
  EN --> TUI["swarm-tui"]
  LA --> CLI["app/game"]
  TUI --> CLI
```

## Essayer
```bash
git clone https://github.com/swarm-game/swarm.git
ghcup install ghc 9.8.2 --set
ghcup install cabal
cabal run -O0 swarm:exe:swarm
```

## Coût et pièges
La compilation depuis les sources est longue et demande la chaîne Haskell. Le site du jeu propose des installations plus simples.

## Ce que ce n'est pas
Pas un cadre de simulation multi-agents pour l'IA. La licence reste à lire.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer pour la veille métier : un jeu intéressant, sans interface d'apprentissage documentée.

