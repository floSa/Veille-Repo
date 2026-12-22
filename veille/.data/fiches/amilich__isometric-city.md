---
schema: 1
depot: amilich/isometric-city
source_readme_sha: 2abeb782bfbba209
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# amilich/isometric-city

> Jeux web de construction de ville et de parc d'attractions isométriques sur canvas.

## Le problème
Étudier un moteur isométrique sans bibliothèque de jeu demande un exemple complet.

## Ce que ça fait vraiment
Rendu HTML5 Canvas natif avec tri en profondeur, circulation de véhicules, piétons et économie.
Placement de bâtiments, sauvegarde de plusieurs villes, interface tactile.
Écrit en TypeScript avec Next.js 16.

## Comment c'est branché
```mermaid
flowchart TD
  CFG["next.config.js"] --> APP["src/app"]
  APP --> COMP["src/components"]
  COMP --> LIB["src/lib"]
  COMP --> HK["src/hooks"]
  COMP --> G["src/games"]
  LIB --> EX["public/example-states"]
```

## Essayer
```bash
git clone https://github.com/amilich/isometric-city.git
cd isometric-city
npm install
npm run dev
```

## Coût et pièges
Node 18 ou plus. Jouable en ligne sur iso-city.com.

## Ce que ce n'est pas
Pas un moteur de jeu réutilisable ni un simulateur urbain réaliste.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : jeu web, sans lien avec la data ou le MLOps.

