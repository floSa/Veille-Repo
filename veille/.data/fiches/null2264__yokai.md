---
schema: 1
depot: null2264/yokai
source_readme_sha: 05584986e34c1b13
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# null2264/yokai

> **Lecteur de mangas** Android, variante personnelle de Tachiyomi et Mihon.

## Le problème
L'auteur voulait ses propres ajouts et explorer des technologies que l'application d'origine n'aurait pas acceptés.

## Ce que ça fait vraiment
Lit mangas locaux ou téléchargés, avec plusieurs modes de lecture, catégories, suivi AniList ou MyAnimeList, sauvegardes et filtre NSFW. Le code est découpé en modules Gradle et les sources de contenu passent par des extensions.

## Comment c'est branché
```mermaid
flowchart TD
  A["app/src"] --> B["presentation/core"]
  A --> C["domain/src"]
  C --> D["data/src"]
  D --> E["source/api"]
  A --> F["core/main"]
  F --> G["core/archive"]
```

## Essayer
Aucune commande documentée : téléchargement de l'APK.

## Coût et pièges
Android 8 ou plus. Maintenance irrégulière, l'auteur terminant sa thèse ; 285 tickets ouverts.

## Ce que ce n'est pas
Pas un fournisseur de contenu : l'application n'héberge rien et la légalité des sources ajoutées t'incombe.

## Alternatives
Aucune comparaison dans le README : Tachiyomi et Mihon sont cités comme projets d'origine.

## Pour toi
À ignorer : loisir de lecture, sans lien avec la data ou l'IA.

