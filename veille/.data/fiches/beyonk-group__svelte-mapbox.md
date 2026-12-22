---
schema: 1
depot: beyonk-group/svelte-mapbox
source_readme_sha: 2409d77d3b70c2ea
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node, clé d'API]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# beyonk-group/svelte-mapbox

> **Composants Svelte** de carte et de géocodage Mapbox, pour les développeurs d'interfaces cartographiques.

## Le problème
Intégrer Mapbox dans Svelte oblige à gérer soi-même le chargement lourd de la bibliothèque et ses événements.
Le rendu serveur complique encore la mise en place.

## Ce que ça fait vraiment
Fournit `Map`, `Marker`, `Geocoder` et des contrôles (navigation, géolocalisation, échelle).
Les appels de méthodes passent par une file d'attente tant que la carte n'est pas prête.
Les propriétés `center` et `zoom` sont réactives et liables dans les deux sens.
Compatible SvelteKit et SSR.

## Comment c'est branché
```mermaid
flowchart TD
  PAGE["src/routes/+page.svelte"] --> CMP["src/lib/components.js"]
  ENV[".env : clé d'accès"] --> PAGE
  EQ["src/routes/_Earthquakes.svelte"] --> PAGE
  CMP --> MBX["src/lib/mapbox.js"]
  MBX --> ASSET["src/lib/asset-loader.js"]
```

## Essayer
```bash
npm install --save-dev @beyonk/svelte-mapbox
npm run dev
```

## Coût et pièges
Il faut un jeton Mapbox, soumis aux tarifs du service. Le géocodeur ajoute environ 0,5 Mo au bundle.
Régler la hauteur de `.mapboxgl-map` en CSS, sinon la carte peut ne pas s'afficher correctement.

## Ce que ce n'est pas
Pas un fournisseur de cartes : tout repose sur Mapbox.
L'accès direct via `getMap` est déconseillé, la carte n'étant pas forcément prête.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Surveiller : utile pour afficher des données géographiques dans un tableau de bord Svelte, sans intérêt si tu travailles en Python.

