# beyonk-group/svelte-mapbox

> **Svelte components** for Mapbox maps and geocoding, for developers of map interfaces.

## The problem
Integrating Mapbox into Svelte forces you to handle the heavy loading of the library and its events yourself.
Server-side rendering complicates the setup further.

## What it actually does
Provides `Map`, `Marker`, `Geocoder` and controls (navigation, geolocation, scale).
Method calls go through a queue until the map is ready.
The `center` and `zoom` properties are reactive and two-way bindable.
Compatible with SvelteKit and SSR.

## How it is wired
```mermaid
flowchart TD
  PAGE["src/routes/+page.svelte"] --> CMP["src/lib/components.js"]
  ENV[".env : clé d'accès"] --> PAGE
  EQ["src/routes/_Earthquakes.svelte"] --> PAGE
  CMP --> MBX["src/lib/mapbox.js"]
  MBX --> ASSET["src/lib/asset-loader.js"]
```

## Trying it
```bash
npm install --save-dev @beyonk/svelte-mapbox
npm run dev
```

## Cost and gotchas
You need a Mapbox token, subject to the service's pricing. The geocoder adds about 0.5 MB to the bundle.
Set the height of `.mapboxgl-map` in CSS, otherwise the map may not display correctly.

## What it is not
Not a map provider: everything relies on Mapbox.
Direct access via `getMap` is discouraged, as the map is not necessarily ready.

## Alternatives
None named in the README.

## For you
Watch: useful for displaying geographic data in a Svelte dashboard, of no interest if you work in Python.
