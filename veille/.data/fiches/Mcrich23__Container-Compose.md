---
schema: 1
depot: Mcrich23/Container-Compose
source_readme_sha: 9ca1fd2407803aa8
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# Mcrich23/Container-Compose

> **CLI** Swift lançant des fichiers Compose avec Apple Container, pour développeurs sur Mac.

## Le problème
Apple Container ne lit pas les fichiers Docker Compose, ce qui empêche de lancer une pile multi-services existante.

## Ce que ça fait vraiment
Lit `docker-compose.yml` et `.env`, ordonne les services selon leurs dépendances.
Crée et lance les conteneurs, avec volumes et réseaux ; sous-commandes `up`, `build` et `down`.
Le support est annoncé comme limité.

## Comment c'est branché
```mermaid
flowchart TD
  APP["Application.swift"] --> UP["ComposeUp.swift"]
  APP --> DOWN["ComposeDown.swift"]
  UP --> PROJ["ComposeProject.swift"]
  PROJ --> DC["DockerCompose.swift"]
  DC --> SVC["Service.swift"]
  UP --> AC["Apple Container"]
  DOWN --> AC
```

## Essayer
```sh
brew update
brew install container-compose
container-compose up
```

## Coût et pièges
Gratuit, Mac avec Apple Container requis. Le DNS n'est pas configuré automatiquement sur macOS 15 : préférer macOS 26.

## Ce que ce n'est pas
Pas un habillage de Docker ni de Docker Compose.
La compatibilité avec Compose n'est que partielle.

## Alternatives
Non documenté dans le README.

## Pour toi
À surveiller si tu développes sur Mac avec des piles de services IA, car il évite Docker Desktop mais reste partiel.

