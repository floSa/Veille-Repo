---
schema: 1
depot: VincentGarreau/particles.js
source_readme_sha: 0dab262385eab4a7
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique, dernier commit ancien]
verdict: ignorer
---

# VincentGarreau/particles.js

> **Bibliothèque** JavaScript qui dessine des particules animées configurables sur un canvas.

## Le problème
Coder à la main un fond animé interactif est répétitif.

## Ce que ça fait vraiment
Lit une configuration JSON : nombre, couleur, forme, liaisons, mouvement.
Réagit au survol et au clic (attraction, répulsion, ajout).
Une démo et un générateur en ligne permettent d'exporter la configuration.

## Comment c'est branché
```mermaid
flowchart TD
  H["demo/index.html"] --> P["particles.js"]
  H --> A["demo/js/app.js"]
  A --> J["particles.json"]
  J --> P
  A --> S["stats.js"]
```

## Essayer
```bash
npm install particles.js
bower install particles.js --save
```

## Coût et pièges
Gratuit, MIT. Dernier push en mars 2024, 363 issues ouvertes.

## Ce que ce n'est pas
Effet purement décoratif, pas une bibliothèque de visualisation de données.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Décor sans valeur pour un travail data, et plus guère maintenu.

