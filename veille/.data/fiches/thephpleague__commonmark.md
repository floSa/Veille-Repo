---
schema: 1
depot: thephpleague/commonmark
source_readme_sha: 56b11a9b2a63a2fe
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# thephpleague/commonmark

> Analyseur Markdown extensible en PHP, compatible CommonMark et GitHub-Flavored Markdown.

## Le problème
Convertir du Markdown en HTML dans une application PHP en respectant la spécification.

## Ce que ça fait vraiment
`CommonMarkConverter` convertit du CommonMark en HTML ; `GithubFlavoredMarkdownConverter` ajoute liens automatiques, tableaux, listes de tâches et texte barré. Options `html_input` et `allow_unsafe_links` pour du contenu non fiable. Extensions et intégrations (Laravel, Symfony, Drupal, Twig).

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  M["Texte Markdown UTF-8"] --> C["CommonMarkConverter"]
  M --> G["GithubFlavoredMarkdownConverter"]
  C --> H["HTML"]
  G --> H
  X["Extensions"] --> C
```

## Essayer
```bash
composer require league/commonmark
composer test
./tests/benchmark/benchmark.php
```

## Coût et pièges
Gratuit, BSD-3-Clause. PHP 7.4 ou plus avec `mbstring` requis. Sur du contenu d'utilisateurs, régler `html_input` et `allow_unsafe_links` ; ajouter HTML Purifier si le HTML brut est autorisé. Un seul mainteneur principal.

## Ce que ce n'est pas
Pas un convertisseur d'autres encodages que UTF-8 et ASCII. Une mise à jour mineure peut changer le HTML produit.

## Alternatives
Aucune alternative nommée dans le README (le port de référence commonmark.js est cité comme base).

## Pour toi
À ignorer : bibliothèque PHP, hors de ta pile data / IA / MLOps.

