---
schema: 1
depot: imfing/hextra
source_readme_sha: 7f89d959238b9cb5
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: surveiller
---

# imfing/hextra

> Thème Hugo pour sites de documentation et blogs, avec recherche et mode sombre.

## Le problème
Monter un site de documentation propre demande du travail sur la mise en page et la recherche.
Les générateurs basés sur Node alourdissent la chaîne.

## Ce que ça fait vraiment
Thème basé sur Tailwind : mise en page responsive, recherche hors ligne avec FlexSearch, LaTeX, diagrammes, shortcodes.
Gère le multilingue et les balises SEO.
Ne nécessite ni JavaScript à écrire ni Node pour l'utiliser.

## Comment c'est branché
```mermaid
flowchart TD
  HU["hugo.toml"] --> BO["layouts/baseof.html"]
  BO --> DOC["layouts/docs/single.html"]
  BO --> BL["layouts/blog/list.html"]
  DOC --> SC["_shortcodes/cards.html"]
  FR["i18n/fr.yaml"] --> PA["_partials/navbar.html"]
  CT["docs/content"] --> DOC
```

## Essayer
Aucune commande documentée : utiliser le bouton « Use this template » du dépôt Hextra Starter Template.

## Coût et pièges
Il faut Hugo installé (binaire unique). Le modèle fournit un workflow GitHub Pages.

## Ce que ce n'est pas
Pas un générateur de documentation d'API à partir du code.
Ce n'est qu'un thème : Hugo reste nécessaire.

## Alternatives
- Nextra : source d'inspiration citée, à préférer si tu es déjà sur Next.js.

## Pour toi
À surveiller : bon choix si tu dois publier la documentation d'un projet ML sans chaîne Node.

