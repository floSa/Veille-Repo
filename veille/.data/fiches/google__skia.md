---
schema: 1
depot: google/skia
source_readme_sha: d9852d77cd36827c
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [matière insuffisante]
verdict: ignorer
---

# google/skia

> **Bibliothèque graphique 2D** pour dessiner texte, formes et images.

## Le problème
Obtenir un rendu 2D cohérent sur CPU et GPU de plusieurs plateformes est complexe.

## Ce que ça fait vraiment
Expose son API dans `include/`, avec rendu CPU et backends GPU Ganesh et Graphite.
Compile ses shaders avec SkSL.
Des modules ajoutent animations, mise en page de paragraphes et CanvasKit.

## Comment c'est branché
```mermaid
flowchart TD
  api["include/core"] --> core["src/core"]
  gpu["include/gpu"] --> back["src/gpu"]
  back --> sksl["src/sksl"]
  mod["modules/skottie"] --> core
  tests["tests/ et gm/"] --> core
```

## Essayer
Aucune commande dans le README : voir https://skia.org.

## Coût et pièges
Gratuit, BSD-3-Clause. La compilation passe par GN ou Bazel et n'est pas triviale.

## Ce que ce n'est pas
Pas une bibliothèque de graphiques ni de visualisation de données.
Pas un moteur 3D.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : moteur de rendu bas niveau, loin des besoins data ou IA ; les bibliothèques de tracé suffisent.

