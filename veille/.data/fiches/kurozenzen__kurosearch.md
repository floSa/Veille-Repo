---
schema: 1
depot: kurozenzen/kurosearch
source_readme_sha: 3ba8afa62e62d18d
ecrite_le: 2026-12-22
nature: app
deploiement: SaaS
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, matière insuffisante]
verdict: ignorer
---

# kurozenzen/kurosearch

> **Application web** pour parcourir le contenu pour adultes de Rule34, sans compte.

## Le problème
La navigation sur Rule34 est jugée peu intuitive par l'auteur.

## Ce que ça fait vraiment
Barre de recherche et résultats avec vue plein écran.
Préférences et favoris stockés en IndexedDB, synchronisables vers Google Drive.
Application SvelteKit.

## Comment c'est branché
```mermaid
flowchart TD
Q["query/+page.svelte"] --> SB["searchbar"]
Q --> RS["results"]
SB --> SE["search-builder.ts"]
SE --> API["ApiClient.ts"]
FAV["favourites"] --> ST["persistent.state"]
ST --> IDB["idb.ts"]
ST --> DR["drive-sync.ts"]
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Gratuit ; la synchronisation demande un compte Google.
Contenu explicite pour adultes ; aucune licence.

## Ce que ce n'est pas
Pas une source de contenu : une interface au-dessus d'un site tiers.
Inadapté à un contexte professionnel.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : contenu adulte, sans usage data ou MLOps.

