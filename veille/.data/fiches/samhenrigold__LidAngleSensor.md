---
schema: 1
depot: samhenrigold/LidAngleSensor
source_readme_sha: 6a48c495a95d6e5b
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: []
verdict: ignorer
---

# samhenrigold/LidAngleSensor

> **Utilitaire macOS** affichant l'angle de l'écran du MacBook, avec un grincement optionnel.

## Le problème
La valeur du capteur d'angle n'est pas exposée à l'utilisateur.

## Ce que ça fait vraiment
Lit le capteur et affiche l'angle dans la fenêtre et la barre de menus.
Convertit l'angle en son : grincement de porte ou thérémine.

## Comment c'est branché
```mermaid
flowchart TD
  APP["LidAngleSensorApp.swift"] --> CV["ContentView.swift"]
  CV --> LAS["LidAngleSensor.swift"]
  LAS --> HC["HardwareCompat.swift"]
  CV --> AC["AudioController.swift"]
  AC --> CR["CreakAudioEngine.swift"]
  AC --> TH["ThereminAudioEngine.swift"]
```

## Essayer
```bash
brew install lidanglesensor
```

## Coût et pièges
MacBook requis ; ne fonctionne pas sur des modèles M1/M2 signalés. Testé sur un M4 ; la compilation demande Xcode.

## Ce que ce n'est pas
Pas un outil de supervision matérielle : c'est un gadget.
Le capteur est codé en dur.

## Alternatives
Aucun dépôt nommé ; le README mentionne une bibliothèque Python accédant au capteur.

## Pour toi
À ignorer : curiosité matérielle, sans usage professionnel.

