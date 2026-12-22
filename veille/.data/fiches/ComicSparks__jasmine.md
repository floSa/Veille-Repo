---
schema: 1
depot: ComicSparks/jasmine
source_readme_sha: 0aed83d323583e9f
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# ComicSparks/jasmine

> **Lecteur de bandes dessinées multiplateforme** en Flutter, à contenu restreint.

## Le problème
Lire et mettre en cache des bandes dessinées d'un service sur mobile et bureau avec une même application.

## Ce que ça fait vraiment
Catégories, recherche, favoris, historique, cache, commentaires et comptes, sur Android, iOS, macOS, Windows et Linux. Le README annonce un service en Rust, absent des fichiers analysés.

## Comment c'est branché
```mermaid
flowchart TD
  main["main.dart"] --> init["init_screen.dart"]
  init --> app["app_screen.dart"]
  app --> reader["comic_reader_screen.dart"]
  app --> dl["comic_download_screen.dart"]
  reader --> meth["basic/methods.dart"]
  dl --> meth
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit. Contenu restreint : vérifier les lois locales. Usage commercial interdit par le README malgré la licence MIT.

## Ce que ce n'est pas
Pas une source de contenus sous droits garantie, ni un lecteur de fichiers générique documenté.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : contenu restreint et aucun lien avec la data ou l'IA.

