---
schema: 1
depot: trey-a-12/LaunchBack
source_readme_sha: 93a62c23751adff2
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique, dernier commit ancien]
verdict: ignorer
---

# trey-a-12/LaunchBack

> **Réimplémentation du Launchpad** classique pour macOS 26, pour utilisateurs qui le regrettent.

## Le problème
macOS Tahoe a remplacé la grille plein écran du Launchpad par un tiroir Spotlight.

## Ce que ça fait vraiment
Affiche les applications installées dans une grille, en SwiftUI, indépendamment de Spotlight.
La version 1.1.0 bêta ajoute le tri manuel et le tri alphabétique.
Dossiers et masquage d'applications restent en projet.

## Comment c'est branché
```mermaid
flowchart TD
  A["LaunchBackApp.swift"] --> B["ContentView.swift"]
  C["LaunchBack.entitlements"] --> A
  D["project.pbxproj"] --> A
  E["LaunchBackUITests"] --> B
  F["LaunchBackTests"] --> B
  D --> G["DMG"]
```

## Essayer
```bash
xattr -d com.apple.quarantine LaunchBack.app
```

## Coût et pièges
La commande retire la quarantaine que macOS applique : le README affirme un faux positif, à vérifier soi-même.
Aucune licence déclarée.

## Ce que ce n'est pas
Ce n'est pas signé de façon rassurante ni complet : les dossiers manquent.

## Alternatives
Aucune nommée pour ce besoin.

## Pour toi
À ignorer, car contourner la quarantaine pour un confort de bureau ne vaut pas le risque.

