---
schema: 1
depot: xigua222/photoo
source_readme_sha: 29ce233e560a6ec5
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: ignorer
---

# xigua222/photoo

> **Application Android de tri de photos** par glissement de cartes, avec analyse entièrement locale.

## Le problème
Trier des milliers de photos une à une décourage.

## Ce que ça fait vraiment
On glisse pour supprimer, mettre en favori ou garder, par lots de 16.
Elle repère photos similaires ou ratées, compresse, retouche les couleurs et dresse des statistiques.
Des modèles embarqués tournent sur le téléphone, sans envoi des photos.

## Comment c'est branché
```mermaid
flowchart TD
  GR["android/gradle"] --> APP["android/app"]
  SC["android/scripts"] --> TF["model.tflite"]
  SC --> COL["palettes JSON"]
  TF --> APP
  COL --> APP
```

## Essayer
```bash
cd android
./gradlew assembleDebug
```

## Coût et pièges
Gratuit, mais la licence interdit modification, redistribution et usage commercial.
Le dépôt contient des instantanés expurgés du code, et la compilation demande le SDK Android.

## Ce que ce n'est pas
Ce n'est pas un logiciel libre.
La promesse de local vient de l'auteur et le code publié ne suit que certaines versions.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, car la licence interdit la réutilisation et l'usage est personnel.

