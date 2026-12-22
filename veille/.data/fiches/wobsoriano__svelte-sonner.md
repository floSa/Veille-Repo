---
schema: 1
depot: wobsoriano/svelte-sonner
source_readme_sha: 95873864d60a07d8
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: ignorer
---

# wobsoriano/svelte-sonner

> **Composant de notifications toast** pour Svelte, port de Sonner.

## Le problème
Coder des notifications empilées, animées et accessibles au clavier est fastidieux.

## Ce que ça fait vraiment
`toast()` appelable partout, rendu par un composant `Toaster`.
Types succès, erreur, promesse et action, thèmes, positions et style Tailwind.

## Comment c'est branché
```mermaid
flowchart TD
  IDX["index.ts"] --> TS["Toaster.svelte"]
  IDX --> ST["toast-state.svelte.ts"]
  TS --> ST
  TS --> T["Toast.svelte"]
  T --> H["helpers.ts"]
  T --> ICO["SuccessIcon.svelte"]
```

## Essayer
```bash
npm i svelte-sonner
```

## Coût et pièges
Gratuit. Sans `Toaster` dans l'application, rien ne s'affiche.

## Ce que ce n'est pas
Ce n'est pas un système de notifications système ou push.
Réservé à Svelte.

## Alternatives
Sonner d'Emil Kowalski : l'original, si ton interface n'est pas en Svelte.

## Pour toi
À ignorer sauf si tu construis une interface Svelte pour un outil de démonstration.

