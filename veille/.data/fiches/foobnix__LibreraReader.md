---
schema: 1
depot: foobnix/LibreraReader
source_readme_sha: 2924fd4c365151f5
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: ignorer
---

# foobnix/LibreraReader

> **Lecteur d'e-books** Android pour de nombreux formats, dont PDF, EPUB, DjVu et CBZ.

## Le problème
Les lecteurs mobiles se limitent souvent à quelques formats de livres.

## Ce que ça fait vraiment
Ouvre PDF, EPUB, MOBI, DjVu, FB2, DOCX, CBZ et d'autres, ainsi que des catalogues OPDS.
Le rendu passe par un moteur natif fondé sur MuPDF.
Existe en versions gratuite, PRO et F-Droid.
La variante F-Droid se construit sans services Google.

## Comment c'est branché
```mermaid
flowchart TD
  GR["build.gradle.kts"] --> APP["app/src"]
  GR --> PRO["libPro"]
  APP --> DEP["libDepFree"]
  APP --> JNI["Builder/jni"]
  JNI --> SRC["Builder/src"]
  FL["fastlane/metadata"] --> APP
```

## Essayer
```bash
cd Builder
./link_to_mupdf_x.x.x.sh
cd ..
./gradlew assembleFdroid
```

## Coût et pièges
Version PRO payante. La construction demande NDK 20 ou plus et un keystore, plus Firebase hors F-Droid. Le README annonce que le développement est gelé à cause de la guerre en Ukraine, malgré des versions récentes.

## Ce que ce n'est pas
Ce n'est pas une librairie ni un outil d'extraction de texte réutilisable. Des composants sous AGPL sont inclus.

## Alternatives
Aucune alternative externe nommée dans le README.

## Pour toi
À ignorer : application de lecture grand public, sans intérêt pour un pipeline de documents.

