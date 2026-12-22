---
schema: 1
depot: keiyoushi/extensions-source
source_readme_sha: fdd0dbcaff6587d8
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# keiyoushi/extensions-source

> **Sources de mangas et comics** en extensions, pour lecteurs compatibles Mihon ou Tachiyomi.

## Le problème
Un lecteur vide ne sait pas interroger les sites de mangas, chacun structuré différemment.

## Ce que ça fait vraiment
Code Kotlin d'intégrations qui récupèrent catalogue, fiches, chapitres et images chez des fournisseurs externes, avec des bases réutilisables (Madara, MangaThemesia, GigaViewer).

## Comment c'est branché
```mermaid
flowchart TD
  R["application de lecture"] --> S["KeiSource.kt"]
  M["Madara.kt"]
  D["DragonTea.kt"] --> M
  T["MangaThemesia.kt"] --> S
  A["AllManga.kt"] --> S
  S --> F["fournisseur de contenu"]
```

## Essayer
Aucune commande documentée. Ajouter le dépôt dans l'application avec l'adresse :
```bash
https://github.com/keiyoushi/extensions/raw/repo/index.pb
```

## Coût et pièges
Travail bénévole : correctifs et nouvelles sources sans délai garanti. Des sites changent et cassent les extensions.

## Ce que ce n'est pas
Pas une application ni un projet affilié à Mihon ou aux fournisseurs de contenu. La légalité des sources n'est pas garantie.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : usage de loisir ; au plus un exemple d'architecture de nombreux scrapers partageant une base.

