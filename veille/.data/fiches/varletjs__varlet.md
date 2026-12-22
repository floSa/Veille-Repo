---
schema: 1
depot: varletjs/varlet
source_readme_sha: 4b7b7c114d3fda17
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# varletjs/varlet

> **Bibliothèque de composants** Vue 3 en Material Design, pour interfaces mobiles et bureau.

## Le problème
Construire boutons, formulaires et dialogues cohérents en Vue depuis zéro est long.

## Ce que ça fait vraiment
Plus de 70 composants, import à la demande, thèmes, mode sombre, internationalisation.
Prise en charge de SSR, Nuxt et TypeScript.
Outillage associé : CLI, playground, extension VSCode, générateur de thèmes.

## Comment c'est branché
```mermaid
flowchart TD
  cli["packages/varlet-cli"] --> ui["packages/varlet-ui"]
  play["packages/varlet-ui-playground"] --> ui
  use["packages/varlet-use"] --> ui
  vsc["packages/varlet-vscode-extension"]
  build["scripts/build.mjs"] --> cli
  rel["scripts/release.mjs"] --> ui
```

## Essayer
```bash
npm i @varlet/ui -S
pnpm add @varlet/ui
```

## Coût et pièges
Gratuit, MIT. L'accessibilité est annoncée comme encore en amélioration.

## Ce que ce n'est pas
Pas utilisable avec React ni Vue 2.
La couverture de tests de plus de 90 % est une affirmation du projet, non vérifiée ici.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : pour une démo data, Streamlit ou Gradio évitent d'écrire du front.

