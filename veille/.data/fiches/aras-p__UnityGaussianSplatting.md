---
schema: 1
depot: aras-p/UnityGaussianSplatting
source_readme_sha: 524b6495e1b28daa
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [GPU]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# aras-p/UnityGaussianSplatting

> Rendu de Gaussian Splatting 3D dans Unity, pour visualiser des scènes capturées.

## Le problème
Les modèles 3D Gaussian Splatting issus de la recherche ne s'affichent pas nativement dans Unity.

## Ce que ça fait vraiment
Charge des fichiers PLY ou SPZ, les envoie au GPU, les trie et les dessine.
Prend en charge les pipelines BiRP, URP et HDRP, avec projets d'exemple.
Propose un rendu trié ou stochastique, et des caméras décrites en JSON.

## Comment c'est branché
```mermaid
flowchart TD
  PLY["PLYFileReader.cs"] --> DATA["GaussianSplatData.cs"]
  SPZ["SPZFileReader.cs"] --> DATA
  DATA --> REND["GaussianSplatRenderer.cs"]
  REND --> SORT["GpuSorting.cs"]
  REND --> SHD["GaussianSplats.shader"]
  URP["URPFeature"] --> COMP["GaussianComposite.shader"]
```

## Essayer
Aucune commande documentée : ouvrir `projects/GaussianExample` dans Unity.

## Coût et pièges
GPU avec D3D12, Metal ou Vulkan ; DX11 ne fonctionne pas. Environ 4,8 Go de VRAM sur la scène de référence pour le visualiseur officiel.
L'auteur n'annonce plus de développement significatif.

## Ce que ce n'est pas
Pas un outil d'entraînement de splats, seulement un moteur d'affichage.
Mobile et web non testés ; les recherches postérieures à 2023 sont absentes.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
Bonne base pour montrer des reconstructions 3D issues de vision par ordinateur, sans attendre d'évolutions.

