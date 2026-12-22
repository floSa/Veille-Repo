---
schema: 1
depot: bjzhou/PhotonCamera
source_readme_sha: bc32698e1ef12d19
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# bjzhou/PhotonCamera

> **Appareil photo** Android open source qui vise le rendu d'un hybride, pour photographes mobiles.

## Le problème
Les applications photo tierces produisent souvent des images trop accentuées.

## Ce que ça fait vraiment
Applique des recettes de couleur et des LUT, fait des rafales et l'empilement multi-images avec super-résolution.
Simule un flou d'ouverture avec le modèle de profondeur midas-v2 en local.
Les scripts de recherche calibrent bruit, matrices couleur et LUT réinjectés dans l'application.

## Comment c'est branché
```mermaid
flowchart TD
  A2["app/build.gradle.kts"] --> A1["app/src Camera2"]
  T1["calc_matrices.py"] --> A1
  T2["calibrate_dng_noise_model.py"] --> A1
  T3["tools/photon_denoise"] --> A1
  R2["scripts/research"] --> R1["research/phocus_glsl"]
  R1 --> R3["docs/research"]
  R3 --> A1
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Android 11 minimum. Le flou est optimisé pour les puces Qualcomm. La simulation de couleur IA s'appuie sur Google Nano Banana 2, service externe dont les conditions ne sont pas documentées.

## Ce que ce n'est pas
Pas une application vidéo : la cible est la photo fixe. Le flou d'arrière-plan reste en cours d'affinage. Les gains de qualité ne sont pas mesurés dans le README.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Surveiller : la calibration du bruit et le débruitage intéressent la vision par ordinateur, à lire côté scripts.

