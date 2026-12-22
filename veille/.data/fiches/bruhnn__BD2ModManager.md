---
schema: 1
depot: bruhnn/BD2ModManager
source_readme_sha: 9c23a9d7634bb8be
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# bruhnn/BD2ModManager

> **Gestionnaire de mods de bureau pour le jeu Brown Dust 2.**

## Le problème
Activer, désactiver et copier des mods à la main dans le dossier du jeu est fastidieux et source d'erreurs.

## Ce que ça fait vraiment
Gère un dossier de mods séparé, avec activation individuelle et aperçu. La synchronisation écrit les mods actifs dans un dossier `BD2MM` de BrownDustX. Deux méthodes : copie, sans droits admin mais lente, ou lien symbolique, rapide mais admin requis.

## Comment c'est branché
```mermaid
flowchart TD
  APP["src/App.vue"] --> PG["src/pages"]
  PG --> ST["src/stores"]
  ST --> CO["src/composables"]
  CO --> LIB["src-tauri/src/lib.rs"]
  LIB --> DA["src-tauri/data/characters.json"]
  LIB --> BI["src-tauri/binaries BD2Sconverter"]
```

## Essayer
Aucune commande documentée. Télécharger la dernière version, choisir le dossier du jeu, installer BepInEx et BrownDustX, puis synchroniser.

## Coût et pièges
BepInEx et BrownDustX se récupèrent sur leur Discord. Avant de désinstaller le jeu, désynchroniser en mode lien symbolique, sinon le désinstallateur peut effacer tes mods.

## Ce que ce n'est pas
Ne fournit pas les mods et n'installe pas BrownDustX à ta place. Toute modification n'est appliquée qu'après synchronisation. Lié à un seul jeu.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : outil de modding d'un jeu précis, sans rapport avec ton métier.

