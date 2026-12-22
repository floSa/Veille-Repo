---
schema: 1
depot: MewX/light-novel-library_Wenku8_Android
source_readme_sha: 45c6cf0718aaa5f8
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# MewX/light-novel-library_Wenku8_Android

> **Application Android de lecture de light novels du site Wenku8, code ouvert en chinois.**

## Le problème
Lire et mettre en cache des light novels sur mobile sans application dédiée est pénible.

## Ce que ça fait vraiment
Application Material Design avec bibliothèque, recherche, classements et téléchargement hors ligne.
Deux moteurs de lecture : pagination horizontale ou défilement vertical.
La version courante (app-v2) dépend d'un module api-stub, l'API réelle n'étant pas publique.
Les anciennes versions sont archivées.

## Comment c'est branché
```mermaid
flowchart TD
  GR["LightNovelLibrary/build.gradle"] --> APP["app-v2"]
  APP --> API["api-stub"]
  V1["previous_versions/v1.30"] --> API
  V0["previous_versions/v0.5.2.1"] --> V1
  DD["docs/designs"] --> APP
```

## Essayer
Aucune commande documentée. Le README indique un projet Android Studio.

## Coût et pièges
Sans l'API réelle, une compilation ne récupère pas forcément de contenu.
Le README historique annonçait un arrêt de maintenance et des contraintes de droits d'auteur sur les textes.

## Ce que ce n'est pas
Pas un service de lecture officiel. La documentation décrit surtout la structure et les formats de fichiers de versions anciennes.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer : application de lecture de niche, avec un code ancien et aucun rapport avec l'IA.

