---
schema: 1
depot: plone/volto
source_readme_sha: b4bcff52ac2a193b
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node, service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: ignorer
---

# plone/volto

> **Interface React** par défaut du CMS Plone 6, pour sites et intranets.

## Le problème
Plone a besoin d'une interface d'édition moderne pour tirer parti de ses types de contenu et permissions.

## Ce que ça fait vraiment
Communique avec Plone par son API REST.
Fournit l'éditeur Pastanaga, à base de blocs extensibles.
Se prolonge par des add-ons npm, dans un monorepo aux paquets publiés séparément.

## Comment c'est branché
```mermaid
flowchart TD
  W["pnpm-workspace.yaml"] --> V["packages/volto"]
  V --> R["registry"]
  V --> C["components"]
  S["volto-slate"] --> V
  T["types"] --> V
  M["Makefile"] --> D["docs/source"]
```

## Essayer
Aucune commande dans le README, qui renvoie à la documentation d'installation de Plone. Une démo en ligne est disponible.

## Coût et pièges
Gratuit, MIT. Demande un serveur Plone (Python) en plus de Node. Plus de 700 issues ouvertes.

## Ce que ce n'est pas
Pas un CMS autonome : sans Plone, il ne sert à rien, sauf usage headless documenté à part.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : sauf mission sur un portail Plone, ce CMS n'apporte rien à la data ou au MLOps.

