---
schema: 1
depot: xai-org/x-algorithm
source_readme_sha: f42bdc76d2f9905c
ecrite_le: 2026-12-22
nature: doc
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# xai-org/x-algorithm

> **Code** du fil « For You » de X : recherche, classement par transformer et filtrage de visibilité.

## Le problème
Les systèmes de recommandation à grande échelle sont rarement visibles.
Sans le code, on ignore comment candidats, scores et filtres s'enchaînent.

## Ce que ça fait vraiment
`home-mixer` assemble le fil : posts des comptes suivis (`thunder`), hors réseau (`phoenix`, `simclusters`), populaires.
Phoenix prédit la probabilité de chaque action, puis les poids combinent ces prédictions en un score.
`vm-ranker` diversifie par processus déterminantal ; `visibility-filtering` affiche, masque ou avertit.
Le code d'entraînement de Phoenix et un générateur de données synthétiques sont inclus.

## Comment c'est branché
```mermaid
flowchart TD
  T["thunder"] --> H["home-mixer"]
  P["phoenix"] --> H
  S["simclusters"] --> H
  H --> V["vm-ranker"]
  V --> F["visibility-filtering"]
  B["botmaker et scarecrow"] --> F
  A["agatha et bdsm"] --> F
```

## Essayer
Aucune commande documentée dans l'extrait fourni du README. Le code se lit ; `phoenix/` permet un entraînement de démonstration sur données synthétiques.

## Coût et pièges
Gratuit, Apache-2.0. Aucune instruction d'exécution d'ensemble lue ; les données réelles ne sont pas fournies.
Certaines règles de modération sont volontairement absentes.

## Ce que ce n'est pas
Pas un système déployable clé en main.
Les défauts publiés ne disent pas forcément ce qui tourne en production : voir la section sur les expériences.
Les poids multiplient des probabilités prédites, pas des compteurs bruts.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À lire pour la conception d'un recommandeur à étages (candidats, classement, filtres, diversité) : une référence concrète pour un ingénieur ML.

