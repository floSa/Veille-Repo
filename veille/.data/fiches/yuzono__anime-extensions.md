---
schema: 1
depot: yuzono/anime-extensions
source_readme_sha: d4eb72c8bd21a31c
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# yuzono/anime-extensions

> Catalogue d'extensions de sources pour les lecteurs d'animés Android Anikku et Aniyomi.

## Le problème
Ces lecteurs n'ont pas de sources par défaut : il faut des extensions qui interrogent les sites.

## Ce que ça fait vraiment
Chaque extension parcourt et cherche un site, puis récupère détails, épisodes et liens vidéo.
Des bibliothèques partagées couvrent réseau, extraction vidéo et proxy M3U8.
Inclut des intégrations comme Stremio.

## Comment c'est branché
```mermaid
flowchart TD
  APP["Anikku ou Aniyomi"] --> SRC["src/all"]
  APP --> MS["lib-multisrc"]
  SRC --> EX["lib extracteurs"]
  EX --> HOST["Hébergeurs vidéo"]
  MS --> NET["core/network"]
  APP --> ST["stremio/AddonManager.kt"]
```

## Essayer
Aucune commande documentée : ajouter l'URL du dépôt dans l'application.

## Coût et pièges
Les sources viennent de sites tiers sans lien avec le projet : légalité à vérifier. Corrections bénévoles, près de 290 issues ouvertes.

## Ce que ce n'est pas
Ce n'est pas l'application, ni un fournisseur de contenu.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : extensions de loisir avec un risque juridique, hors de ton domaine.

