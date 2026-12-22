---
schema: 1
depot: lynnswap/NeoSimulator
source_readme_sha: 24955e2d85d12350
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, matière insuffisante]
verdict: ignorer
---

# lynnswap/NeoSimulator

> **Application macOS légère pour afficher et piloter les simulateurs Apple.**

## Le problème
Travailler avec les simulateurs iPhone, iPad, Watch, TV et Vision Pro demande une interface plus légère.
Le README ne détaille pas les griefs.

## Ce que ça fait vraiment
Affiche les simulateurs tant que l'application est ouverte, avec barre latérale et inspecteur.
Parle à CoreSimulator et CoreDevice par liaisons natives. Device Hub reste sélectionnable.

## Comment c'est branché
```mermaid
flowchart TD
  A["AppDelegate.swift"] --> U["DeviceWindowController.swift"]
  U --> K["DeviceSession.swift"]
  A --> S["NeoSimulatorSidebar"]
  S --> M["SimulatorManagerModel.swift"]
  M --> H["SimulatorHostController.swift"]
  H --> IO["CoreSimulator.swift"]
  IO --> N["NativeBindings.swift"]
```

## Essayer
Aucune commande documentée : télécharger le DMG depuis les Releases et glisser l'application dans Applications.

## Coût et pièges
Gratuit (MIT). Mac Apple Silicon, macOS 26.4+, Xcode 27+ avec les runtimes de simulateur.

## Ce que ce n'est pas
Pas un simulateur en soi : il s'appuie sur ceux d'Xcode.
Ne tourne ni sur Intel ni hors macOS.

## Alternatives
- Device Hub : l'hôte d'affichage alternatif, choisi dans les réglages.

## Pour toi
Ignorer : outil de développement Apple, hors de ton profil data et IA.

