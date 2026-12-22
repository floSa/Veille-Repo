---
schema: 1
depot: berkaycatak/adaptive_platform_ui
source_readme_sha: b16a498f788f5f3d
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# berkaycatak/adaptive_platform_ui

> **Widgets Flutter rendus en natif iOS 26, Cupertino ou Material selon la plateforme.**

## Le problème
Une même interface Flutter paraît étrangère sur les iOS récents.

## Ce que ça fait vraiment
Propose barres d'outils et d'onglets UIKit avec effet Liquid Glass, boutons, menus, dialogues et champs.
Choisit le rendu selon la version d'iOS ; Material 3 sur Android.
Garde une barre d'outils fixe au-dessus du navigateur, avec tout routeur.

## Comment c'est branché
```mermaid
flowchart TD
  ENT["adaptive_platform_ui.dart"] --> SRC["lib/src"]
  SRC --> IOS["ios Package.swift"]
  SRC --> AND["android/src"]
  EX["example/lib"] --> ENT
  TST["test"] --> SRC
```

## Essayer
Aucune commande d'installation dans la partie fournie du README ; on utilise `AdaptiveScaffold` et `AdaptiveApp` en Dart.

## Coût et pièges
Cible iOS 15 minimum depuis la version 1.0, avec migration à prévoir depuis 0.1.x.
Ajouter les délégués de localisation, sinon les sélecteurs restent en anglais.

## Ce que ce n'est pas
Pas un framework d'application.
Certains effets n'existent que sur iOS 26 et plus.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer : interface mobile Flutter, sans lien avec la donnée ou les modèles.

