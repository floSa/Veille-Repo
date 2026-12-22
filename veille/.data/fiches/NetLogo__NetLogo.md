---
schema: 1
depot: NetLogo/NetLogo
source_readme_sha: db86e9d92a112141
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: surveiller
---

# NetLogo/NetLogo

> **Environnement de modélisation** multi-agents pour enseignants, étudiants et chercheurs en simulation.

## Le problème
Étudier des phénomènes émergents demande de simuler de nombreux agents en interaction.
Écrire ce moteur et sa visualisation soi-même est long.

## Ce que ça fait vraiment
Il fournit un langage dédié, analysé puis exécuté par un moteur Scala et Java.
On l'utilise avec une interface graphique ou sans, pour des expériences automatisées.
Des extensions ajoutent entre autres des données géographiques, et BehaviorSearch explore les paramètres.

## Comment c'est branché
```mermaid
flowchart TD
  PC["parser-core"] --> CORE["netlogo-core"]
  CORE --> HL["netlogo-headless"]
  CORE --> GUI["netlogo-gui"]
  EXT["extensions"] --> CORE
  BS["behaviorsearch"] --> HL
  SBT["build.sbt"] --> CORE
```

## Essayer
Aucune commande dans le README : la version compilée se télécharge depuis le site, et la compilation est décrite dans le wiki.

## Coût et pièges
Gratuit. Compiler depuis les sources demande un environnement Java et sbt, présenté comme perfectible.

## Ce que ce n'est pas
Ce dépôt s'adresse aux développeurs de NetLogo, pas aux utilisateurs.
Ce n'est pas un cadre de modélisation en Python ni un outil pour agents LLM.

## Alternatives
Aucune citée dans le README.

## Pour toi
À surveiller si tu fais de la simulation multi-agents ou de l'enseignement, sinon son langage dédié s'intègre mal à une chaîne data en Python.

