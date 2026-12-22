---
schema: 1
depot: srwi/EverythingToolbar
source_readme_sha: e5af38352ab37678
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: ignorer
---

# srwi/EverythingToolbar

> **Recherche de fichiers** instantanée dans la barre des tâches Windows, propulsée par Everything.

## Le problème
La recherche Windows est lente.
Everything est rapide mais n'est pas intégré à la barre des tâches.

## Ce que ça fait vraiment
Ajoute un champ ou une icône de recherche à la barre des tâches, avec filtres, regex et actions personnalisées.
Interroge le service Everything par IPC ; aperçu possible via QuickLook ou Seer.
Deux modes : lanceur (Windows 11) ou deskband (Windows 10).

## Comment c'est branché
```mermaid
flowchart TD
  EXP["Explorer Windows"] --> DB["EverythingToolbar.Deskband"]
  LA["EverythingToolbar.Launcher"] --> UI["vues WPF"]
  DB --> UI
  UI --> SE["sous-système de recherche"]
  SE --> SDK["EverythingSDK"]
  SDK --> SV["service Everything"]
```

## Essayer
```bash
winget install srwi.everythingtoolbar.launcher
```

## Coût et pièges
Windows 10 ou 11, .NET Desktop Runtime 8.0 et Everything 1.4.1 ou plus (la version Lite ne convient pas).

## Ce que ce n'est pas
Pas un moteur de recherche : sans Everything, il ne fait rien.
Ne fonctionne pas sous Linux ni macOS.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer pour la veille métier : confort de poste Windows, sans lien avec la data.

