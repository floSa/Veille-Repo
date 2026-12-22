---
schema: 1
depot: optiscaler/OptiScaler
source_readme_sha: bbeb7eab65b3c3d0
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [GPU]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# optiscaler/OptiScaler

> **Intergiciel Windows qui remplace l'upscaler des jeux compatibles DLSS, FSR ou XeSS.**

## Le problème
Un jeu impose ses upscalers, pas toujours adaptés à la carte graphique du joueur.

## Ce que ça fait vraiment
DLL injectée qui intercepte les appels d'upscaling (DX11, DX12, Vulkan) et les redirige vers un autre moteur. Génération d'images expérimentale et surcouche de réglage.

## Comment c'est branché
```mermaid
flowchart TD
  D["dllmain.cpp"] --> H["hooks"]
  H --> I["inputs"]
  I --> FP["FeatureProvider_Dx12.cpp"]
  FP --> DL["DLSSFeature.cpp"]
  FP --> F["FFXFeature.cpp"]
  FP --> X["XeSSFeature.cpp"]
  C["Config.cpp"] --> FP
```

## Essayer
Aucune commande documentée : installation décrite dans le wiki.

## Coût et pièges
Gratuit. FSR4 est officiellement limité aux GPU RDNA3 et RDNA4. Le README interdit l'usage en ligne (risque de bannissement par l'anti-triche).

## Ce que ce n'est pas
Pas un ajout d'upscaling aux jeux qui n'en ont pas. Pas de site ni de gestionnaire officiel.

## Alternatives
Aucune comme substitut ; dlssg-to-fsr3 est intégré.

## Pour toi
Confort de jeu uniquement, sans rapport avec le travail ML.

