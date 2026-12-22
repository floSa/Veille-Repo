---
schema: 1
depot: mmistakes/mm-github-pages-starter
source_readme_sha: ef5125e533a616f5
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [compte à créer]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence non déclarée, dernier commit ancien, matière insuffisante, mainteneur unique]
verdict: ignorer
---

# mmistakes/mm-github-pages-starter

> **Gabarit de site** Jekyll avec le thème Minimal Mistakes, prêt pour GitHub Pages.

## Le problème
Configurer de zéro un blog Jekyll avec pagination, archives et recherche prend du temps.

## Ce que ça fait vraiment
Fournit articles et pages d'exemple, navigation, barre auteur, archives par année, catégorie et tag, page 404 et recherche.
Le thème est chargé à distance.

## Comment c'est branché
```mermaid
flowchart TD
  GF["Gemfile"] --> CF["_config.yml"]
  CF --> NV["navigation.yml"]
  CF --> IX["index.html"]
  PO["_posts"] --> IX
  PO --> AR["pages d'archives"]
```

## Essayer
Aucune commande documentée : bouton « Use this template » puis remplacer le contenu.

## Coût et pièges
Gratuit avec un compte GitHub. Dernier push en 2024.

## Ce que ce n'est pas
Pas le thème lui-même, seulement un point de départ.

## Alternatives
- Minimal Mistakes : le thème, à installer directement dans un site existant.

## Pour toi
Ignorer : utile seulement si tu veux monter vite un blog technique, et le dépôt n'a plus bougé depuis longtemps.

