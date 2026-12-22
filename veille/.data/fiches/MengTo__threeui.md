---
schema: 1
depot: MengTo/threeui
source_readme_sha: dfbad6f2a996638c
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: freemium
maturite: expérimental
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# MengTo/threeui

> **Des composants visuels WebGL et shaders** pour React, destinés aux développeurs de pages vitrines.

## Le problème
Écrire des fonds animés en shaders pour une page web demande des compétences graphiques rares.

## Ce que ça fait vraiment
Publie sur npm 50 composants parents et leurs variantes gratuites, avec source complète.
Un site Vite permet de les parcourir et de copier le code.
Certains rendent des documents HTML entiers et exigent des fichiers copiés dans le dossier public.
Les composants Pro se téléchargent avec une CLI authentifiée.

## Comment c'est branché
```mermaid
flowchart TD
  main["src/main.tsx"] --> app["src/App.tsx"]
  app --> browse["components/BrowsePage.tsx"]
  browse --> cat["data/shaders.tsx"]
  sync["sync-community-from-main.mjs"] --> cat
  pkg["src/package-components/"] --> idx["src/index.ts"]
  cli["packages/cli"] --> pkg
```

## Essayer
```bash
npm install
npm run dev
npm install @designcodeio/threeui
npx @designcodeio/threeui-cli add cross-beam
```

## Coût et pièges
Version Community gratuite ; la CLI `add` exige un compte ThreeUI Pro payant.
Dépôt créé en août 2026, synchronisé depuis un projet privé.

## Ce que ce n'est pas
Ce n'est pas un moteur 3D comme une bibliothèque de scènes, et le Pro n'est pas open source.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : effets visuels pour sites vitrines, sans utilité pour un travail data ou MLOps.

