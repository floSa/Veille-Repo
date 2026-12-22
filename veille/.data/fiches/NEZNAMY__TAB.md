---
schema: 1
depot: NEZNAMY/TAB
source_readme_sha: d34d17ade3846150
ecrite_le: 2026-12-22
nature: extension
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# NEZNAMY/TAB

> Plugin Minecraft d'affichage d'informations aux joueurs, pour administrateurs de serveurs.

## Le problème
L'affichage natif de la liste des joueurs et des noms est peu personnalisable et varie selon la plateforme serveur.

## Ce que ça fait vraiment
Il affiche des informations configurables aux joueurs. La logique commune est partagée, avec un module d'adaptation pour Bukkit, BungeeCord, Velocity, Fabric, Forge et NeoForge, le tout réuni en un seul jar universel. Les fonctions sont détaillées dans le wiki.

## Comment c'est branché
```mermaid
flowchart TD
  API["api/src"] --> SH["shared/src"]
  SH --> BK["bukkit/src"]
  SH --> VL["velocity/src"]
  SH --> FB["fabric/src"]
  SH --> NF["neoforge/src"]
  BL["build-logic/src"] --> JAR["jar universel"]
  BK --> JAR
```

## Essayer
```bash
./gradlew build
```

## Coût et pièges
Gratuit, Apache-2.0. La compilation demande un JDK 25 minimum. L'auteur n'accepte plus les demandes de fonctionnalités et ne fait pas de support gratuit.

## Ce que ce n'est pas
Ce n'est pas un service d'assistance : les issues servent aux bugs, pas à l'aide de configuration.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : plugin de jeu, sans rapport avec un travail data ou MLOps.

