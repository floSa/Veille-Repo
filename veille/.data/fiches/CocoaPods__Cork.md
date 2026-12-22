---
schema: 1
depot: CocoaPods/Cork
source_readme_sha: 02160ef2fee883ab
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [dernier commit ancien]
verdict: ignorer
---

# CocoaPods/Cork

> **Module Ruby d'affichage en console**, utilisé par CocoaPods, pour auteurs d'outils en ligne de commande.

## Le problème
Mettre en forme sections, listes et avertissements à la main se répète d'un outil à l'autre.

## Ce que ça fait vraiment
La classe Board écrit des messages et des notices en vert.
Elle affiche des sections avec listes étiquetées.
Elle enregistre des avertissements avec actions proposées, puis les imprime.

## Comment c'est branché
```mermaid
flowchart TD
  GEM["cork.gemspec"] --> ENTRY["lib/cork.rb"]
  ENTRY --> BOARD["board.rb"]
  ENTRY --> VER["gem_version.rb"]
  BOARD --> WRAP["text_wrapper.rb"]
  SPEC["spec/board_spec.rb"] --> BOARD
```

## Essayer
Aucune commande shell documentée ; l'usage est en Ruby avec Cork::Board.new().

## Coût et pièges
Ruby requis. Dernier push en novembre 2025.

## Ce que ce n'est pas
Ce n'est pas un cadre d'analyse d'arguments.
Ce n'est pas une interface interactive en terminal.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : utilitaire Ruby, sans équivalence d'usage dans une pile Python.

