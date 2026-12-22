---
schema: 1
depot: scier/MetalSplatter
source_readme_sha: 212113814f20d070
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# scier/MetalSplatter

> **Bibliothèque Swift** affichant des scènes 3D Gaussian Splatting sur iOS, macOS et visionOS.

## Le problème
Visualiser un splat entraîné sur un appareil Apple demande d'écrire un moteur de rendu Metal.

## Ce que ça fait vraiment
Lit PLY, SPZ et .splat via PLYIO et SplatIO, trie et découpe les points en blocs et les rend avec des shaders Metal, en stéréo sur Vision Pro. Application d'exemple minimale.

## Comment c'est branché
```mermaid
flowchart TD
  PLY["PLYReader.swift"] --> SIO["SplatIO"]
  SIO --> REN["SplatRenderer.swift"]
  REN --> SORT["SplatSorter.swift"]
  REN --> CH["SplatChunk.swift"]
  REN --> SH["SplatProcessing.metal"]
  APP["MetalKitSceneRenderer.swift"] --> REN
```

## Essayer
Aucune commande documentée : ouvrir `SampleApp/MetalSplatter_SampleApp.xcodeproj`, choisir la configuration Release et lancer.

## Coût et pièges
Gratuit. Il faut Xcode, et un compte développeur pour iOS ou visionOS. En Debug, le chargement est plus de dix fois plus lent.

## Ce que ce n'est pas
Ce n'est pas un outil d'entraînement (voir Nerfstudio pour produire les scènes), et la documentation est absente. L'application Vision Pro du même nom n'est pas open source.

## Alternatives
Aucune citée comme concurrente dans le README.

## Pour toi
À surveiller si vous travaillez sur la reconstruction 3D et devez montrer un résultat sur Apple ; sinon hors sujet.

