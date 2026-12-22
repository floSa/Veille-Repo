---
schema: 1
depot: svar-widgets/core
source_readme_sha: bf8ca96d84059ff9
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# svar-widgets/core

> **Plus de trente composants d'interface Svelte avec TypeScript et thèmes clair et sombre.**

## Le problème
Reconstruire boutons, formulaires, calendrier et notifications prend du temps.

## Ce que ça fait vraiment
Fournit contrôles de formulaire, sélecteur de date, popups, onglets et panneau latéral.
Des composants annexes couvrent menu, barre d'outils, tâches, commentaires et envoi de fichiers.
Thèmes personnalisables par variables CSS.

## Comment c'est branché
```mermaid
flowchart TD
  ix["widget/src/index.ts"] --> bu["Button.svelte"]
  ix --> dp["DatePicker.svelte"]
  dp --> hl["helpers/dropdown.ts"]
  ix --> wi["Willow.svelte"]
  loc["packages/locales"] --> dp
  rt["demos/routes.js"] --> dp
```

## Essayer
```bash
vp i
vp run build
vp run start
```
Ces commandes servent à modifier la bibliothèque ; à l'usage on importe `@svar-ui/svelte-core`.

## Coût et pièges
Pour contribuer, vite-plus et les espaces de travail pnpm sont obligatoires ; `npm` ne fonctionne pas.

## Ce que ce n'est pas
Pas utilisable hors Svelte.
Ce paquet n'est pas la grille de données ni le diagramme de Gantt.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer : tes démos data passeront plutôt par des outils Python que par une interface Svelte.

