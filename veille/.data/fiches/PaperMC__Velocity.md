---
schema: 1
depot: PaperMC/Velocity
source_readme_sha: 24d873aaecb5f9c8
ecrite_le: 2026-12-22
nature: service
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# PaperMC/Velocity

> Proxy de serveurs Minecraft avec API de plugins, pour administrateurs de réseaux de jeu.

## Le problème
Relier plusieurs serveurs Minecraft derrière une seule adresse demande un proxy.

## Ce que ça fait vraiment
Gère les connexions des joueurs et les route vers Paper, Sponge, Fabric ou Forge.
Expose une API de plugins.
Utilise du code natif pour la compression.

## Comment c'est branché
```mermaid
flowchart TD
  ROOT["build.gradle.kts"] --> BL["build-logic"]
  ROOT --> PR["proxy/"]
  PR --> API["api/"]
  PR --> NS["native/src"]
  NB["build-support"] --> NS
```

## Essayer
```bash
./gradlew build
```

## Coût et pièges
Java requis. JAR `-all` dans `proxy/build/libs`, configuration générée au premier lancement.

## Ce que ce n'est pas
Pas un serveur de jeu : un intermédiaire.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : hébergement de jeu, sans rapport avec la data ou le MLOps.

