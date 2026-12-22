---
schema: 1
depot: PuruVJ/macos-web
source_readme_sha: 9f1370e6f186ee54
ecrite_le: 2026-12-22
nature: app
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [matière insuffisante]
verdict: ignorer
---

# PuruVJ/macos-web

> **Reproduction web** du bureau macOS en Svelte, projet personnel de démonstration.

## Le problème
Aucun besoin métier : l'auteur voulait recréer le bureau macOS sans posséder de Mac.

## Ce que ça fait vraiment
Imite dans le navigateur le bureau de Monterey : dock, barre supérieure, fenêtres et quelques applications.
Écrit en Svelte avec Vite et SCSS, sans bibliothèque de composants.

## Comment c'est branché
Schéma tiré de l'architecture du code.
```mermaid
flowchart TD
  M["main.ts"] --> D["Desktop"]
  D --> W["fenêtres"]
  D --> DK["Dock"]
  D --> TB["TopBar"]
  W --> APP["applications"]
  APP --> ST["src/state"]
  CFG["src/configs"] --> DK
```

## Essayer
Aucune commande documentée. La démo est sur macos-web.app.

## Coût et pièges
Gratuit sous MIT.

## Ce que ce n'est pas
Ce n'est pas un système d'exploitation ni une émulation de macOS, seulement son apparence.

## Alternatives
- PuruVJ/macos-preact : l'ancienne version en Preact.

## Pour toi
À ignorer, car c'est une vitrine front sans fonction utile à un travail data.

