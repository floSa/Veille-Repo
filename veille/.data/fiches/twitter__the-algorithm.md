---
schema: 1
depot: twitter/the-algorithm
source_readme_sha: 858ddbd306e0ac5b
ecrite_le: 2026-12-22
nature: service
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: entreprise
alertes: [licence copyleft, dernier commit ancien]
verdict: surveiller
---

# twitter/the-algorithm

> **Code du système de recommandation** de X, à lire comme étude de cas d'ingénierie ML.

## Le problème
Les architectures de recommandation à grande échelle sont rarement publiées, on les devine à partir d'articles.

## Ce que ça fait vraiment
Services et travaux qui sélectionnent, classent et filtrent les publications : sources de candidats, classement léger puis lourd, filtres de visibilité.
Modèles d'embeddings (SimClusters, TwHIN) et serveur de modèles en Rust (navi).
Couvre le fil « For You » et les notifications.

## Comment c'est branché
```mermaid
flowchart TD
  user(("X user")) --> home["home-mixer"]
  home --> search["search index"]
  home --> mixer["tweet-mixer"]
  home --> heavy["heavy-ranker"]
  search --> light["light-ranker"]
  home --> visibility["visibility-filters"]
  home --> signals["user-signal-service"]
```

## Essayer
Aucune commande documentée : des fichiers Bazel BUILD existent, sans BUILD ni WORKSPACE à la racine.

## Coût et pièges
Gratuit sous AGPL-3.0. Non exécutable tel quel : ni données, ni build complet.

## Ce que ce n'est pas
Pas une bibliothèque de recommandation réutilisable, ni forcément le code en production aujourd'hui. Le framework `twml` est hérité de TensorFlow v1.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À lire pour la découpe candidats, classement, filtrage, transposable à tes systèmes ; n'essaie pas de le faire tourner.

