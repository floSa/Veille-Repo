---
schema: 1
depot: ppy/osu-web
source_readme_sha: 6c80a573762345cc
ecrite_le: 2026-12-22
nature: service
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft, matière insuffisante]
verdict: ignorer
---

# ppy/osu-web

> **Partie web** du jeu osu!, construite sur Laravel, pour ses développeurs et contributeurs.

## Le problème
Le jeu a besoin d'un site et d'une API pour comptes, contenus et traductions.
Le README n'en dit pas davantage.

## Ce que ça fait vraiment
D'après le code, les routes Laravel passent par des contrôleurs, des modèles et des transformateurs d'API.
Les pages sont rendues en Blade et complétées en TypeScript, avec des tâches en arrière-plan.

## Comment c'est branché
```mermaid
flowchart TD
  R["routes/web.php"] --> H["app/Http"]
  H --> M["app/Models"]
  H --> T["app/Transformers"]
  H --> V["resources/views"]
  V --> JS["resources/js"]
  J["app/Jobs"] --> M
```

## Essayer
Aucune commande documentée dans le README : il renvoie à un guide d'installation.

## Coût et pièges
Gratuit, licence AGPL-3.0 : un service modifié doit publier son code. Il faut monter l'environnement complet.

## Ce que ce n'est pas
Pas le jeu lui-même ni un CMS générique à réutiliser tel quel.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer, car c'est le site d'un jeu, intéressant seulement comme exemple d'application Laravel de grande taille.

