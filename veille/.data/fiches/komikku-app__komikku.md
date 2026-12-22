---
schema: 1
depot: komikku-app/komikku
source_readme_sha: 122d0194300c66fb
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# komikku-app/komikku

> **Lecteur de mangas** Android, dérivé de TachiyomiSY et Mihon, avec des sources par extensions.

## Le problème
Suivre des mangas sur plusieurs sites sans bibliothèque unifiée ni suivi de lecture est fastidieux.

## Ce que ça fait vraiment
Lit en ligne ou en local, avec lecteur configurable.
Synchronise la progression avec MyAnimeList, AniList et d'autres suivis.
Ajoute suggestions, catégories masquées, fusion d'entrées et thèmes par couverture.
Sauvegardes locales et mise à jour planifiée de la bibliothèque.

## Comment c'est branché
```mermaid
flowchart TD
  APP["app"] --> PC["presentation-core"]
  APP --> DOM["domain"]
  DOM --> DATA["data"]
  DATA --> CORE["core/common"]
  DOM --> SAPI["source-api"]
  SAPI --> SLOC["source-local"]
  APP --> I18N["i18n"]
```

## Essayer
Aucune commande documentée : télécharger la dernière version publiée.

## Coût et pièges
Gratuit, Android 8.0 ou plus. Les sources viennent d'extensions tierces, dont certaines pour adultes, et le droit des contenus n'est pas garanti.

## Ce que ce n'est pas
L'application n'héberge aucun contenu et n'est affiliée à aucun fournisseur. Ce n'est pas une librairie légale en soi.

## Alternatives
Aucune alternative nommée avec son dépôt dans le README, qui cite Mihon, SY, J2K et Neko comme sources.

## Pour toi
À ignorer : loisir de lecture, sans apport pour la data ou l'IA.

