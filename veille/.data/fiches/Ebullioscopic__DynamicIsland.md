---
schema: 1
depot: Ebullioscopic/DynamicIsland
source_readme_sha: bd33fdbb92c9cd69
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# Ebullioscopic/DynamicIsland

> **Application macOS** (Atoll) transformant l'encoche du MacBook en zone d'activités.

## Le problème
L'encoche du MacBook occupe de la place sans rien apporter.

## Ce que ça fait vraiment
Affiche média, activités en direct, minuteurs et indicateurs système autour de l'encoche, avec extensions Swift et JavaScript. Construit sur boring.notch.

## Comment c'est branché
```mermaid
flowchart TD
  E["DynamicIslandApp.swift"] --> CV["ContentView.swift"]
  CV --> C["components"]
  C --> M["managers"]
  M --> H["helpers"]
  M --> R["mediaremote-adapter"]
  R --> F["MediaRemoteAdapter"]
```

## Essayer
```bash
git clone https://github.com/Ebullioscopic/Atoll.git && cd Atoll
open DynamicIsland.xcodeproj
```

## Coût et pièges
macOS 14.6 ou plus, Xcode 16 pour compiler. L'application demande des autorisations système.

## Ce que ce n'est pas
Pas une application pour Linux ou Windows, ni pour un Mac sans encoche en priorité.

## Alternatives
- boring.notch : projet de base dont Atoll reprend les fondations.

## Pour toi
Ignorer : confort visuel sur Mac, sans apport à un travail data ou IA.

