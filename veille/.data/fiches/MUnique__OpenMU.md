---
schema: 1
depot: MUnique/OpenMU
source_readme_sha: a2d83c9dd1487fa7
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: []
verdict: ignorer
---

# MUnique/OpenMU

> **Un serveur réécrit de zéro pour le MMORPG MU Online, pour passionnés.**

## Le problème
Les serveurs privés existants dérivent souvent de code décompilé, difficile à étendre.

## Ce que ça fait vraiment
Serveur en C# visant surtout la saison 6 épisode 3, protocole anglais.
Les paquets réseau alimentent la logique de jeu, persistée à part.
Un panneau d'administration web pilote le serveur.
Variantes de déploiement : tout-en-un, distribué, Kubernetes.

## Comment c'est branché
```mermaid
flowchart TD
  NET["src/Network"] --> GS["src/GameServer"]
  GS --> GL["src/GameLogic"]
  GL --> P["src/Persistence"]
  W["src/Web"] --> GL
  D["deploy/all-in-one"] --> GS
  T["tests/MUnique.OpenMU.Tests"] --> GL
```

## Essayer
```bash
cd docs-website
npm install
npm start
```
Ces commandes ne lancent que la documentation ; le serveur passe par l'image Docker munique/openmu.

## Coût et pièges
Aucune version publiée à ce jour. Il faut un client de jeu compatible, non fourni.

## Ce que ce n'est pas
Ce n'est pas un jeu complet ni le serveur officiel de MU Online.
Le projet est en développement.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : serveur de jeu en C#, utile seulement comme exemple d'architecture, sans lien avec tes sujets.

