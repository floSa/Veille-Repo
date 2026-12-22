---
schema: 1
depot: vuejs/docs
source_readme_sha: 7a9052c3e87c2bc9
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier, matière insuffisante]
verdict: ignorer
---

# vuejs/docs

> Sources de la documentation officielle de Vue, pour ses lecteurs et ses contributeurs.

## Le problème
Une documentation de framework doit suivre ses évolutions.
Il faut une base commune où la corriger et l'enrichir.

## Ce que ça fait vraiment
Le dépôt contient les pages Markdown de vuejs.org et son thème.
VitePress génère le site statique à partir de `src`, avec des composants Vue intégrés.
Des guides de rédaction encadrent les contributions.
Le déploiement s'appuie sur les fichiers netlify.toml et vercel.json.

## Comment c'est branché
```mermaid
flowchart TD
  src["src Markdown"] --> vp[".vitepress/config.ts"]
  theme[".vitepress/theme"] --> vp
  vp --> ci[".github/workflows"]
  ci --> net["netlify.toml"]
  ci --> ver["vercel.json"]
```

## Essayer
Aucune commande documentée dans le README, qui renvoie aux guides de VitePress et de rédaction.

## Coût et pièges
Gratuit à lire.
La licence n'est pas identifiée par GitHub : la vérifier avant toute réutilisation.

## Ce que ce n'est pas
Pas le code du framework Vue.
Pas un générateur de documentation réutilisable tel quel.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf contribution à Vue : ce sont des pages de documentation front-end, hors du périmètre data et IA.

