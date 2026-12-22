---
schema: 1
depot: tachyons-css/tachyons
source_readme_sha: 86dcad172e72ea60
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# tachyons-css/tachyons

> **CSS utilitaire léger** pour composer des interfaces responsives directement dans le HTML.

## Le problème
Écrire du CSS sur mesure produit des règles redondantes qui se cassent entre elles.

## Ce que ça fait vraiment
Fournit des classes à usage unique : espacements, flexbox, couleurs, typographie, grille.
Environ 14 Ko, mobile d'abord, 490 combinaisons de couleurs accessibles.
Les modules de `src` sont assemblés avec PostCSS.

## Comment c'est branché
```mermaid
flowchart TD
  IDX["src/tachyons.css"] --> SP["_spacing.css"]
  IDX --> FX["_flexbox.css"]
  IDX --> CO["_colors.css"]
  PKG["package.json"] --> CSS["css/tachyons.css"]
  IDX --> CSS
  CSS --> HTML["HTML"]
```

## Essayer
```bash
git clone https://github.com/tachyons-css/tachyons.git
npm install
npm run build
```
Sans build, un lien CDN unpkg vers `tachyons.min.css` suffit.

## Coût et pièges
Gratuit. Node seulement pour recompiler.

## Ce que ce n'est pas
Pas un kit de composants interactifs ni un framework JavaScript.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer, car les interfaces de démo data passent plutôt par des outils qui gèrent déjà le style.

