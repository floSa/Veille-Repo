---
schema: 1
depot: RyanYuuki/AnymeX
source_readme_sha: 347dc815587e18c1
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# RyanYuuki/AnymeX

> **Client de suivi** d'animes et mangas sur AniList, MyAnimeList et Simkl.

## Le problème
Tenir sa progression à jour sur plusieurs services de suivi est répétitif.

## Ce que ça fait vraiment
Gère la progression via les API officielles des trois services.
Accepte des extensions tierces dont le développeur décline la responsabilité.

## Comment c'est branché
```mermaid
flowchart TD
  U(("Utilisateur")) --> APP["Client AnymeX"]
  APP --> AL["AniList API"]
  APP --> MAL["MyAnimeList API"]
  APP --> SK["Simkl API"]
  AND["MainActivity.kt"] --> APP
  WIN["main.cpp"] --> APP
```

## Essayer
Aucune commande documentée : télécharger une version depuis les liens du dépôt.

## Coût et pièges
Comptes sur les services suivis. L'usage d'extensions tierces engage ta responsabilité légale.

## Ce que ce n'est pas
Ce n'est pas un hébergeur ni un fournisseur de contenus.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer, car c'est un loisir sans rapport avec la data.

