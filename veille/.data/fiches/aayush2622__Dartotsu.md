---
schema: 1
depot: aayush2622/Dartotsu
source_readme_sha: fd4bb29ede1303e8
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: ignorer
---

# aayush2622/Dartotsu

> Application Flutter pour suivre listes d'animés, mangas et romans sur cinq plateformes.

## Le problème
Les listes sont réparties entre plusieurs services de suivi et plusieurs appareils.

## Ce que ça fait vraiment
Suit avec AniList, MyAnimeList, Simkl, Kitsu, MangaBaka et MangaUpdates.
Découverte, calendrier des sorties, fonctions sociales et mode hors ligne.
Des extensions tierces peuvent être ajoutées.

## Comment c'est branché
```mermaid
flowchart TD
  MA["lib/main.dart"] --> DI["lib/DI.dart"]
  MA --> SCR["lib/Screen"]
  SCR --> CR["lib/Core"]
  SCR --> WG["lib/Widgets"]
  CR --> API["lib/Api"]
  NX["nix"] --> MA
```

## Essayer
```bash
nix run github:aayush2622/Dartotsu/main#prerelease
```

## Coût et pièges
Gratuit, avec un compte sur les services de suivi ; la responsabilité du contenu des extensions t'incombe.

## Ce que ce n'est pas
Ce n'est pas un service de streaming : aucun contenu n'est hébergé ni fourni.

## Alternatives
- Dantotsu : l'application d'origine dont c'est la réécriture.

## Pour toi
À ignorer : application de loisir sans apport data ou IA.

