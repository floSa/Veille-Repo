---
schema: 1
depot: Stengo/DeskPad
source_readme_sha: cdb26313a4e38bb4
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: surveiller
---

# Stengo/DeskPad

> **Écran virtuel macOS affiché dans une fenêtre, pour partager un espace de travail lisible.**

## Le problème
Partager un très grand écran entier rend le contenu illisible pour un public équipé d'un écran plus petit.

## Ce que ça fait vraiment
Crée un moniteur virtuel et le reflète dans la fenêtre de l'application, qu'on partage en visio.
macOS le traite comme un écran branché et la résolution se règle dans les préférences système.
La barre de titre bleuit quand la souris passe sur l'écran virtuel.

## Comment c'est branché
```mermaid
flowchart TD
  main["main.swift"] --> ad["AppDelegate.swift"]
  ad --> store["Store.swift"]
  store --> mw["SideEffectsMiddleware.swift"]
  mw --> scr["ScreenConfigurationSideEffect.swift"]
  mw --> mouse["MouseLocationSideEffect.swift"]
  store --> view["ScreenViewController.swift"]
```

## Essayer
```bash
brew install --cask deskpad
```

## Coût et pièges
Gratuit sous MIT, macOS uniquement.
L'écran virtuel s'appuie sur un en-tête d'API privée (`CGVirtualDisplayPrivate.h`), qu'une mise à jour système peut casser.

## Ce que ce n'est pas
Pas un outil d'enregistrement ni de visioconférence : il fournit seulement la fenêtre à partager.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À garder sous la main si tu fais des démos sur grand écran Mac ; sans lien avec la data au-delà de ce confort.

