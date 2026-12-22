---
schema: 1
depot: adityatelange/hugo-PaperMod
source_readme_sha: 558393d571644c60
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# adityatelange/hugo-PaperMod

> **Thème Hugo responsive pour blogs et sites personnels, sans chaîne de build Node.**

## Le problème
Construire un blog Hugo lisible impose d'écrire soi-même gabarits, recherche, métadonnées et mode sombre.

## Ce que ça fait vraiment
Thème avec trois modes de page d'accueil, mode clair et sombre, multilingue, recherche côté client via Fuse.js, métadonnées Open Graph, images de couverture, table des matières et copie des blocs de code. Les ressources sont traitées par le pipeline intégré de Hugo.

## Comment c'est branché
```mermaid
flowchart TD
  H["Site Hugo"] --> L["layouts"]
  L --> S["single.html"]
  L --> LI["list.html"]
  H --> IDX["index.json"]
  SEA["search.html"] --> JS["fastsearch.js"]
  JS --> F["Fuse.js"]
```

## Essayer
Aucune commande documentée dans le README, qui renvoie au guide d'installation du wiki.

## Coût et pièges
Gratuit. Nécessite Hugo ; l'hébergement est à prévoir séparément.

## Ce que ce n'est pas
Pas un CMS ni un hébergeur. Pas un outil de documentation technique structurée. Il ne fonctionne qu'avec Hugo.

## Alternatives
- hugo-paper : le thème dont PaperMod est dérivé, plus dépouillé.

## Pour toi
Bon choix pour un blog technique statique, sans Node à maintenir ; hors du cœur data.

