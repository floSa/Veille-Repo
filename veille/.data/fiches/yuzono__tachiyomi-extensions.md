---
schema: 1
depot: yuzono/tachiyomi-extensions
source_readme_sha: e2a68c4b3d5143be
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

# yuzono/tachiyomi-extensions

> **Catalogue** d'extensions de sources de mangas pour Komikku, Mihon et compatibles.

## Le problème
Les applications de lecture n'incluent pas les sources : il faut des adaptateurs par site.

## Ce que ça fait vraiment
Chaque adaptateur gère navigation, recherche, fiches, chapitres et pages d'un site.
Le code commun fournit réseau et familles de sites.
Fusionne automatiquement les mises à jour de Keiyoushi toutes les six heures.

## Comment c'est branché
```mermaid
flowchart TD
  APP["Application lectrice"] --> KS["KeiSource.kt"]
  KS --> AM["AllManga.kt"]
  KS --> LR["LANraragi.kt"]
  AM --> HTTP["OkHttp.kt"]
  LR --> HTTP
  AM --> SITE["Fournisseurs de contenu"]
```

## Essayer
Aucune commande : ajouter dans l'application l'URL `https://github.com/yuzono/manga-repo/raw/repo/index.pb`.

## Coût et pièges
Gratuit ; la licéité des contenus servis dépend des sites visés, non affiliés. Les sources cassent quand les sites changent.

## Ce que ce n'est pas
Pas une application de lecture ni un hébergeur de contenus.
Le projet n'est pas affilié aux applications compatibles.

## Alternatives
- Keiyoushi : le dépôt amont dont il reprend les mises à jour.

## Pour toi
À ignorer : loisir de lecture, avec un risque juridique sur les contenus et aucun apport professionnel.

