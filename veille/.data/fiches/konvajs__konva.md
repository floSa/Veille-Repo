---
schema: 1
depot: konvajs/konva
source_readme_sha: 69569f138f138b19
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# konvajs/konva

> Framework canvas 2D à graphe de scène pour éditeurs, tableaux blancs et diagrammes interactifs.

## Le problème
Le canvas HTML est un dessin brut : sans graphe d'objets, gérer événements, glisser-déposer et transformations est fastidieux.

## Ce que ça fait vraiment
Graphe Stage, Layer, Group, Shape où chaque forme a ses événements, son glisser-déposer, ses transformations, ses animations, son cache et son export. Filtres, rendu côté serveur via `canvas`, `skia-canvas` ou `@napi-rs/canvas`, et dessin dans un Web Worker. Intégrations React, Vue, Svelte et Angular.

## Comment c'est branché
```mermaid
flowchart TD
  ST["src/Stage.ts"] --> LY["src/Layer.ts"]
  LY --> GR["src/Group.ts"]
  GR --> SH["src/Shape.ts"]
  SH --> CV["src/Canvas.ts"]
  CV --> CX["src/Context.ts"]
  CX --> BK["canvas-backend.ts ou skia-backend.ts"]
```

## Essayer
```bash
npm install konva
npm install konva canvas
```

## Coût et pièges
Gratuit, MIT selon le README (licence détectée « non identifiée » par GitHub). Côté Node, un moteur de rendu à installer à part. Le projet est porté par l'équipe de Polotno, un SDK d'éditeur commercial.

## Ce que ce n'est pas
Pas un éditeur complet : un moteur de dessin. L'éditeur prêt à l'emploi est Polotno, payant.

## Alternatives
Polotno : SDK commercial construit sur Konva, pour intégrer un éditeur de design déjà fait.

## Pour toi
Ignorer : bibliothèque d'interface graphique web, sans rapport direct avec ton travail data/IA.

