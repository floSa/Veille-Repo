---
schema: 1
depot: IacobIonut01/ReFra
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

# IacobIonut01/ReFra

> **Galerie Android libre** en Jetpack Compose, anciennement nommée Gallery.

## Le problème
Parcourir et retoucher ses médias sans dépendre d'une application propriétaire.

## Ce que ça fait vraiment
Écrans dans `app/feature`, base commune dans `app/core` et `app/commonApp`.
Le module `editor` traite images et vidéos jusqu'au code natif.
`scripts/native` compile les bibliothèques HEIF et de codec.
Variante `offline` sans réseau.

## Comment c'est branché
```mermaid
flowchart TD
  feat["app/feature"] --> core["app/core"]
  feat --> common["app/commonApp"]
  feat --> eui["editor/ui"]
  eui --> render["editor/render"]
  render --> nat["editor/native"]
  scr["scripts/native"] --> nat
```

## Essayer
```bash
# Aucune commande documentée : installer via F-Droid, Google Play,
# GitHub Releases ou Obtainium.
```

## Coût et pièges
Gratuit (Apache-2.0), version Play Store payante. Android 11 minimum.
Vérifier l'empreinte de signature publiée pour un APK téléchargé à la main.

## Ce que ce n'est pas
Pas un projet distinct de Gallery : même arbre, nouveau nom.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : doublon de Gallery et application grand public sans lien avec la data.

