---
schema: 1
depot: IacobIonut01/Gallery
source_readme_sha: 376535fbce5d6dd8
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# IacobIonut01/Gallery

> **Galerie photo et vidéo Android** libre en Jetpack Compose, publiée sous le nom ReFra.

## Le problème
Les galeries préinstallées sont souvent fermées, liées à un cloud ou pauvres en fonctions.

## Ce que ça fait vraiment
Gestion des médias avec corbeille, carte de localisation et fournisseurs cloud comme Immich ou ownCloud.
Une variante `offline` retire toutes les fonctions en ligne.
Éditeur d'images et de vidéos avec code natif ; un module contient des modèles d'IA.

## Comment c'est branché
```mermaid
flowchart TD
  feat["app/feature"] --> core["app/core"]
  feat --> ml["app/ml-models"]
  feat --> eui["editor/ui"]
  eui --> ecore["editor/core"]
  eui --> render["editor/render"]
  render --> nat["editor/native"]
  eui --> vid["editor/video-codec"]
```

## Essayer
```bash
# Aucune commande documentée : installer via F-Droid, Google Play,
# GitHub Releases ou Obtainium.
```

## Coût et pièges
Gratuit (Apache-2.0) ; la version Google Play est payante comme soutien.
Android 11 minimum ; des permissions réseau et de localisation hors variante `offline`.

## Ce que ce n'est pas
Pas un service de sauvegarde.
Les modèles d'IA ne sont pas documentés dans le README.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer pour le métier ; le module de modèles embarqués n'est à regarder que si tu fais de l'inférence sur mobile.

