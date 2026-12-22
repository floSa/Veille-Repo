---
schema: 1
depot: TryGhost/Source
source_readme_sha: b43318bbbcd82e60
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# TryGhost/Source

> **Thème par défaut** du CMS Ghost, en gabarits Handlebars, pour les éditeurs de sites.

## Le problème
Un site Ghost a besoin d'un thème lisible et personnalisable.

## Ce que ça fait vraiment
`default.hbs` porte l'en-tête et le pied de page ; les autres gabarits affichent accueil, listes, articles, tags et auteurs.
Gulp et PostCSS compilent les styles et empaquettent un zip à téléverser.
Des gabarits nommés par slug permettent des pages sur mesure.

## Comment c'est branché
```mermaid
flowchart TD
  PJ["package.json"] --> GU["gulpfile.js"]
  DF["default.hbs"] --> HM["home.hbs"]
  DF --> PO["post.hbs"]
  DF --> IX["index.hbs"]
  IX --> PC["partials/post-card.hbs"]
  LE["locales/en.json"] --> DF
```

## Essayer
```bash
pnpm install
pnpm dev
pnpm zip
```

## Coût et pièges
Gratuit, MIT. Il faut Node, pnpm et une instance Ghost pour l'utiliser.

## Ce que ce n'est pas
Ce n'est pas Ghost lui-même ni un générateur de site statique.
Ce dépôt suit le développement ; les versions stables sont dans les releases.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer sauf blog sur Ghost : c'est un thème web, pas un outil data ou IA.

