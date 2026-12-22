---
schema: 1
depot: fumiama/copymanga
source_readme_sha: 4c43d89c796abf14
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, dépend d'un SaaS]
verdict: ignorer
---

# fumiama/copymanga

> **Application Android tierce** pour lire et télécharger les mangas d'un service chinois.

## Le problème
L'auteur veut un client limité aux fonctions de base, hors application officielle.

## Ce que ça fait vraiment
Parcourt l'accueil, les catégories et le classement, recherche et lit des mangas.
Suit la progression en local et dans le cloud.
Télécharge les chapitres en `zip` d'images `webp`.
Utilise l'API de l'application officielle.

## Comment c'est branché
Schéma simplifié d'après le diagramme fourni.
```mermaid
flowchart TD
  SG["settings.gradle"] --> AB["app/build.gradle"]
  BG["build.gradle"] --> AB
  AB --> SRC["app/src"]
  AB --> LIB["app/libs"]
  SRC --> FL["fastlane/metadata"]
```

## Essayer
Aucune commande documentée ; l'application est distribuée sur F-Droid.

## Coût et pièges
Gratuit, GPL-3.0. Les contenus viennent du service officiel et l'auteur décline toute responsabilité.
Le téléchargement est décrit comme lent et sujet aux erreurs.

## Ce que ce n'est pas
Pas l'application officielle ni toutes ses fonctions.
Elle cesse de fonctionner si l'API du service change.

## Alternatives
Aucune alternative en dépôt nommée ; le README renvoie à la version officielle.

## Pour toi
À ignorer : application de lecture de loisir dépendant d'un service tiers, sans intérêt data ou IA.

