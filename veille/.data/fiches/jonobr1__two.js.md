---
schema: 1
depot: jonobr1/two.js
source_readme_sha: 536c3b08dc40fbf1
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: npm
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# jonobr1/two.js

> API de dessin 2D qui rend la même scène en WebGL, canvas ou SVG, pour développeurs web.

## Le problème
Dessiner la même scène graphique en canvas, SVG et WebGL oblige à écrire trois codes différents.

## Ce que ça fait vraiment
Une scène de groupes et de chemins se rend au choix en canvas, SVG ou WebGL. Elle peut importer du SVG assaini (`two.load()`). Elle tourne aussi côté serveur avec node-canvas pour sauvegarder des images.

## Comment c'est branché
```mermaid
flowchart TD
  A["src/two.js"] --> B["src/group.js"]
  B --> C["src/path.js"]
  A --> D["renderers/canvas.js"]
  A --> E["renderers/svg.js"]
  A --> F["renderers/webgl.js"]
```

## Essayer
```bash
npm install --save two.js
npm install canvas   # pour le rendu sans navigateur
```

## Coût et pièges
Gratuit. Le rendu serveur demande node-canvas, installé à part. Le README signale l'absence de tree shaking : l'import principal charge tous les modules.

## Ce que ce n'est pas
Pas un moteur 3D ni une bibliothèque de graphiques de données : c'est un dessin 2D bas niveau, sans axes ni statistiques.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : pour des visualisations de données, une bibliothèque de graphiques est plus directe ; two.js ne vaut que pour du dessin 2D sur mesure.

