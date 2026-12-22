---
schema: 1
depot: dimsemenov/PhotoSwipe
source_readme_sha: b54b8dd7246e834a
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [matière insuffisante, dernier commit ancien]
verdict: ignorer
---

# dimsemenov/PhotoSwipe

> **Bibliothèque JavaScript** de galerie d'images et de visionneuse plein écran, pour développeurs web.

## Le problème
Afficher des images en plein écran avec zoom et gestes tactiles est pénible à coder soi-même.

## Ce que ça fait vraiment
Elle fournit un cœur (`photoswipe.js`) et une surcouche lightbox, avec leur CSS.
La documentation et les démos vivent dans `docs/` et `demo-docs-website/`.
L'auteur prépare une version 6 et demande des retours.

## Comment c'est branché
Schéma simplifié d'après l'arborescence décrite.
```mermaid
flowchart TD
  P["package.json"] --> J["src/js"]
  P --> C["photoswipe.css"]
  J --> K["keyboard.js, opener.js"]
  J --> D["dist/"]
  M["docs/"] --> W["demo-docs-website/"]
  J --> W
```

## Essayer
```bash
npm run build
npm run watch
```

## Coût et pièges
Gratuit sous MIT. Le README est très court : l'installation est renvoyée à la documentation externe.
Une v6 annoncée pourrait changer l'API.

## Ce que ce n'est pas
Pas un gestionnaire ni un hébergeur de photos.
La documentation de la v4 ne s'applique pas à la v5.

## Alternatives
non documenté

## Pour toi
À ignorer : composant d'interface web, à ne ressortir que si une appli de données doit montrer une galerie d'images.

