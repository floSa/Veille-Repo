---
schema: 1
depot: lepoco/wpfui
source_readme_sha: 6cb305bb59196c01
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: ignorer
---

# lepoco/wpfui

> **Bibliothèque de contrôles** au style Fluent pour les applications de bureau WPF.

## Le problème
WPF garde par défaut une apparence datée.
Refaire thèmes, navigation et contrôles modernes à la main coûte cher.

## Ce que ça fait vraiment
Restyle les contrôles de base et en ajoute : navigation, NumberBox, dialogues, snackbar.
Gère thèmes clair et sombre, couleurs d'accent et fond de fenêtre.
Fournit aussi icône de zone de notification, coloration syntaxique et notifications.
Distribuée par NuGet, avec une galerie de démonstration.

## Comment c'est branché
```mermaid
flowchart TD
  APP(("Application WPF")) --> TM["ApplicationThemeManager"]
  TM --> RES["ResourceDictionaryManager"]
  APP --> CTL["Controls"]
  APP --> NAV["NavigationView"]
  NAV --> PP["INavigationViewPageProvider"]
  APP --> TRAY["NotifyIcon"]
```

## Essayer
```bash
winget install 'WPF UI'
```
Cette commande installe la galerie ; la bibliothèque s'ajoute par NuGet.

## Coût et pièges
Besoin réel : .NET et WPF, donc Windows.
La police Segoe Fluent Icons n'est pas redistribuée : à ajouter soi-même avant Windows 11.

## Ce que ce n'est pas
Pas un framework multiplateforme ni un produit Microsoft, même s'il s'inspire de Windows 11.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : interface de bureau .NET, inutile pour des pipelines data ou des modèles.

