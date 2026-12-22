---
schema: 1
depot: ghostty-org/ghostty
source_readme_sha: 5308d2f58b44262e
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# ghostty-org/ghostty

> **Un terminal natif et une bibliothèque embarquable, pour macOS, Linux et développeurs.**

## Le problème
Les terminaux obligent souvent à choisir entre vitesse, fonctions et interface native.
Écrire soi-même un parseur de séquences de terminal est long.

## Ce que ça fait vraiment
L'application gère fenêtres, onglets, découpages et protocoles modernes comme les images Kitty.
Elle s'appuie sur un cœur en Zig, avec SwiftUI et Metal sur macOS, GTK et OpenGL sur Linux.
`libghostty-vt` offre aux programmes C ou Zig l'analyse des séquences et l'état du terminal.

## Comment c'est branché
```mermaid
flowchart TD
  APP["AppDelegate.swift"] --> CTRL["BaseTerminalController.swift"]
  CTRL --> SURF["SurfaceView.swift"]
  CTRL --> SPLIT["SplitTree.swift"]
  SURF --> CORE["vt/terminal.h"]
  CORE --> REN["vt/render.h"]
  LIB["ghostty.h"] --> VT["vt.h"]
```

## Essayer
Aucune commande d'installation dans le README : téléchargement sur le site du projet.
```bash
ghostty +crash-report
```

## Coût et pièges
Gratuit. Les rapports de plantage restent sur la machine, mais contiennent la mémoire des piles : attention avant de les envoyer.

## Ce que ce n'est pas
L'API de `libghostty` n'est pas encore figée et n'a pas de version publiée.
Les séquences propres à Ghostty sont envisagées mais pas implémentées.
Les performances annoncées viennent des auteurs.

## Alternatives
- Ghostling : exemple minimal construit sur `libghostty`, pour voir comment l'intégrer.

## Pour toi
À surveiller : terminal solide à essayer si le tien te freine, et `libghostty` peut servir à un outil interne d'agents en ligne de commande.

