---
schema: 1
depot: dmzz-yyhyy/LightNovelReader
source_readme_sha: 4d2eced3f54e6050
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# dmzz-yyhyy/LightNovelReader

> Application Android de lecture de romans légers, avec sources de données interchangeables.

## Le problème
Lire et suivre des romans de plusieurs sources hors ligne sur mobile est dispersé.

## Ce que ça fait vraiment
Application Kotlin et Jetpack Compose : cache hors ligne, exploration, étagères, export EPUB.
Des plugins ajoutent des sources de données, dont des mangas.
Android 7.0 à 15.

## Comment c'est branché
```mermaid
flowchart TD
  A["app/"] --> API["api/"]
  A --> EP["epub/"]
  A --> K["ktor-browser/"]
  PL["plugin/js"] --> API
  PR["proxy/"] --> API
  B["benchmark/"] --> A
```

## Essayer
Aucune commande d'usage : télécharger depuis GitHub Releases ou F-Droid.

## Coût et pièges
Gratuit. Le contenu dépend de sources tierces, dont la légalité n'est pas traitée.

## Ce que ce n'est pas
Pas une bibliothèque de livres : un lecteur.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : loisir mobile, sans rapport avec la data.

