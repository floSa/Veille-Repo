---
schema: 1
depot: NVIDIA-RTX/Streamline
source_readme_sha: 16ba9583cbcb90e4
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: binaire
prerequis: [GPU]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# NVIDIA-RTX/Streamline

> **SDK d'intégration** de la super-résolution et d'effets graphiques dans les jeux.

## Le problème
Intégrer séparément chaque technologie de super-résolution multiplie le travail.

## Ce que ça fait vraiment
Une intégration unique charge des plugins : DLSS, génération d'images, Reflex, NIS.
Fournit en-têtes, binaires signés et code source, sauf le plugin DLSS-G.

## Comment c'est branché
```mermaid
flowchart TD
  INC["include/ sl.h"] --> CORE["source/core"]
  CORE --> PLG["source/plugins"]
  PLG --> SHD["shaders/"]
  SET["setup.bat et premake.lua"] --> PK["tools/packman"]
  PK --> EXT["external/"]
  EXT --> CORE
```

## Essayer
```bash
setup.bat
./build.bat -production
```

## Coût et pièges
Windows, Visual Studio et GPU compatible. Les binaires se prennent dans les releases.
Des DLL non signées non vérifiées peuvent être remplacées par des modules malveillants.

## Ce que ce n'est pas
Ce n'est pas un modèle d'apprentissage à entraîner.
Le plugin DLSS-G n'est pas compilable.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer, car c'est pour le rendu temps réel et non pour l'entraînement ou l'inférence de modèles.

