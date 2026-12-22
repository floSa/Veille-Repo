---
schema: 1
depot: wasmerio/Python-Scripts
source_readme_sha: 6b57908bf7b5f664
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [version de Python]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# wasmerio/Python-Scripts

> **Recueil de plus de soixante petits scripts** Python d'automatisation, contribués par la communauté.

## Le problème
Des tâches répétitives simples (renommer, convertir, fusionner des PDF) se réécrivent sans cesse.

## Ce que ça fait vraiment
Chaque dossier contient un script et son README : fichiers, images, PDF, JSON vers CSV ou YAML, petits jeux.
Le recueil inclut aussi des exemples sensibles (keylogger, code du livre Black Hat Python) à traiter avec prudence.

## Comment c'est branché
```mermaid
flowchart TD
  U["update_readmes.py"] --> R["README.md"]
  R --> A["Arrange It"]
  R --> D["Duplicate Finder"]
  R --> P["PDF Merger"]
  R --> S["Web Scraper"]
  R --> C["Currency Script"]
```

## Essayer
Aucune commande documentée à la racine ; chaque dossier a son README.

## Coût et pièges
Gratuit avec obligation de créditer le contributeur d'après le README. Les dépendances diffèrent d'un script à l'autre.

## Ce que ce n'est pas
Ce n'est pas une bibliothèque : ni tests communs, ni qualité homogène.
Certains scripts (API Twitter, LinkedIn) peuvent ne plus marcher.

## Alternatives
Non documenté : aucun dépôt concurrent nommé.

## Pour toi
À ignorer, car ce sont des exercices de débutant ; mieux vaut écrire le script avec les bibliothèques de référence.

