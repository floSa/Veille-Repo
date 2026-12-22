---
schema: 1
depot: android/nav3-recipes
source_readme_sha: bed509184ab08a21
ecrite_le: 2026-12-22
nature: doc
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# android/nav3-recipes

> **Recettes de code** pour la bibliothèque Jetpack Navigation 3, destinées aux développeurs Android.

## Le problème
Une nouvelle bibliothèque de navigation s'apprend mal sans exemples isolés par cas d'usage.

## Ce que ça fait vraiment
Chaque recette montre un seul concept dans sa propre `Activity` : piles de retour, liens profonds, scènes, animations, ViewModel, modularisation.
La branche `main` suit la dernière version de Nav3, parfois alpha ; les versions stables sont dans les releases.

## Comment c'est branché
```mermaid
flowchart TD
  pick["RecipePickerActivity.kt"] -.-> basic["basic"]
  pick -.-> deep["deeplink"]
  pick -.-> scenes["scenes"]
  pick -.-> stacks["multiplestacks"]
  pick -.-> mod["modular"]
```

## Essayer
Aucune commande documentée : cloner le dépôt et l'ouvrir dans Android Studio.

## Coût et pièges
Gratuit ; Android Studio requis. Le code sur `main` peut casser avec les versions alpha.

## Ce que ce n'est pas
Ce n'est pas la bibliothèque de navigation elle-même, ni une application à livrer.

## Alternatives
- Compose Multiplatform recipes : la variante multiplateforme.

## Pour toi
À ignorer : utile au seul développement Android avec Compose.

