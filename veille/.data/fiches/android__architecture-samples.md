---
schema: 1
depot: android/architecture-samples
source_readme_sha: 682b1d5bf9b74c3d
ecrite_le: 2026-12-22
nature: doc
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# android/architecture-samples

> **Une application de tâches Android illustrant des architectures testables, pour développeurs mobiles.**

## Le problème
Structurer une application Android pour qu'elle reste testable n'a rien d'évident.

## Ce que ça fait vraiment
Elle montre une interface Jetpack Compose à activité unique, un ViewModel par écran, des flux et coroutines.
La couche de données associe un dépôt, Room et une fausse source distante.
Hilt injecte les dépendances ; des tests unitaires, d'intégration et de bout en bout sont fournis.

## Comment c'est branché
```mermaid
flowchart TD
  A["TodoActivity.kt"] --> N["TodoNavGraph.kt"]
  N --> S["TasksScreen.kt"]
  S --> VM["TasksViewModel.kt"]
  VM --> REP["DefaultTaskRepository.kt"]
  REP --> DB["ToDoDatabase.kt"]
  REP --> NET["TaskNetworkDataSource.kt"]
```

## Essayer
```bash
git clone git@github.com:android/architecture-samples.git
```

## Coût et pièges
Gratuit. Il faut Android Studio, et choisir la branche voulue avant d'ouvrir le projet.

## Ce que ce n'est pas
Ni un gabarit, ni une démonstration de design, ni une application de production avec réseau et authentification.

## Alternatives
- Now in Android : exemple d'application plus proche de la production, cité par le README.

## Pour toi
À ignorer : apprentissage du développement Android, hors périmètre data et MLOps.

