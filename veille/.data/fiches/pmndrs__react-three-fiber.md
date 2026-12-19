---
schema: 1
depot: pmndrs/react-three-fiber
source_readme_sha: 29c7319a41a30b95
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# pmndrs/react-three-fiber

> Moteur de rendu React pour three.js, pour construire des scènes 3D de façon déclarative.

## Le problème
Écrire une scène three.js en impératif devient lourd à relier à l'état et aux composants React.

## Ce que ça fait vraiment
Un `Canvas` crée une racine ; le reconciler traduit le JSX (`mesh`, `ambientLight`...) en objets three.js. Le hook `useFrame` s'abonne à la boucle de rendu, les événements pointeur sont gérés par le store. Existe en version web et React Native. Une version de R3F correspond à une version majeure de React (8 avec 18, 9 avec 19).

## Comment c'est branché
```mermaid
flowchart TD
  W["web/Canvas.tsx"] --> RT["renderer.ts et root.tsx"]
  N["native/Canvas.tsx"] --> RT
  RT --> RC["reconciler.tsx"]
  RT --> ST["store.ts"]
  ST --> LP["loop.ts : boucle de rendu"]
  ST --> EV["events.ts"]
```

## Essayer
```bash
npm install three @types/three @react-three/fiber
```

## Coût et pièges
Gratuit, MIT. Exige de connaître React et three.js. L'affirmation « aucune limitation, aucun surcoût » vient du README, non mesurée.

## Ce que ce n'est pas
Pas une bibliothèque de composants prêts à l'emploi : les aides sont dans `@react-three/drei` et d'autres paquets de l'écosystème.

## Alternatives
Aucune alternative nommée dans le README hors three.js lui-même.

## Pour toi
Ignorer : utile seulement pour des visualisations 3D web ; hors du cœur data/IA/MLOps.

