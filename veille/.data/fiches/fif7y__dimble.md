---
schema: 1
depot: fif7y/dimble
source_readme_sha: 09039f491d71b3ee
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# fif7y/dimble

> **Gestionnaire d'icônes** de la barre de menus pour macOS 27, gratuit et sans télémétrie.

## Le problème
La barre de menus déborde d'icônes, parfois masquées par l'encoche.
On veut les cacher sans les perdre.

## Ce que ça fait vraiment
Trois sections (visible, cachée, toujours cachée) se règlent dans un éditeur ou par ⌘-glisser.
Les icônes reviennent au survol, au clic, au raccourci ou dans un panneau avec recherche.
Il gère les écrans séparément et les lanceurs d'applications.

## Comment c'est branché
```mermaid
flowchart TD
  APP["PelmetApp.swift"] --> ST["AppState.swift"]
  ST --> ENG["MenuBarEngine.swift"]
  ENG --> ENUM["ItemEnumerator.swift"]
  ENG --> MOV["ItemMover.swift"]
  MOV --> PLAN["MovePlan.swift"]
  HK["HotkeyManager.swift"] --> ST
```

## Essayer
```bash
brew install --cask fif7y/tap/dimble
swift test --package-path Packages/PelmetCore
```

## Coût et pièges
Gratuit, macOS 27 obligatoire. L'accès Accessibilité est requis, l'enregistrement d'écran facultatif. Le masquage repose sur une API privée d'Apple qu'une mise à jour peut retirer.

## Ce que ce n'est pas
Pas compatible avec les anciennes versions de macOS. Certaines icônes système restent impossibles à cacher.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer pour la data et l'IA, sauf si ta barre de menus Mac déborde.

