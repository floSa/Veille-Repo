---
schema: 1
depot: TomBursch/kitchenowl
source_readme_sha: f9dedaa5f945914e
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# TomBursch/kitchenowl

> Gestionnaire auto-hébergé de courses, recettes, menus et dépenses, pour les foyers.

## Le problème
Les listes de courses sur papier ou messagerie se désynchronisent. Recettes et dépenses du foyer finissent éparpillées.

## Ce que ça fait vraiment
Une application Flutter, mobile, web et bureau, synchronise la liste entre utilisateurs en temps réel, avec un hors-ligne partiel. Elle gère recettes, planning de repas et soldes du ménage. Une API Flask avec migrations alembic tient les données.

## Comment c'est branché
```mermaid
flowchart TD
  M["kitchenowl/android et ios"] --> L["kitchenowl/lib"]
  L --> A["backend/app"]
  A --> MIG["backend/migrations"]
  DF["Dockerfile"] --> DC["docker-compose.yml"]
  DC --> A
```

## Essayer
Aucune commande dans le README, qui renvoie au guide de démarrage.

## Coût et pièges
Gratuit, mais à héberger soi-même avec Docker. Le projet se déclare en alpha publique.

## Ce que ce n'est pas
Ce n'est pas un service hébergé clé en main. Des casses restent possibles d'après l'auteur.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : outil domestique ; à regarder seulement si vous cherchez un exemple Flask et Flutter.

