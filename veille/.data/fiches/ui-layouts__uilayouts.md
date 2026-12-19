---
schema: 1
depot: ui-layouts/uilayouts
source_readme_sha: 84bf1e8711eb17aa
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# ui-layouts/uilayouts

> Bibliothèque de composants d'interface animés (React, Tailwind) pour développeurs et designers web.

## Le problème
Construire des sites aux interfaces créatives demande de réécrire des composants animés courants.

## Ce que ça fait vraiment
Collection de composants à copier dans un projet : effet blob R3F, ondulation d'image, téléversement de fichier, champ mot de passe, curseur, carrousel Embla, étincelles, glisser-déposer, frise animée, boutons. Utilise tailwindcss et motion (framer-motion). Un espace « Labs » rassemble des expériences.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  P["Projet React"] --> T["tailwindcss"]
  P --> M["motion"]
  P --> U["utils.ts : cn()"]
  P --> H["use-media-query.tsx"]
  U --> C["Composants UI-Layouts"]
  H --> C
```

## Essayer
```bash
npm install motion clsx tailwind-merge
```
Ajouter ensuite la fonction `cn` dans `utils.ts` et le hook `useMediaQuery`, tels que fournis dans le README.

## Coût et pièges
Gratuit, licence MIT. Tailwind à installer à part, plus quelques fichiers utilitaires à créer à la main. Une seule personne derrière le projet.

## Ce que ce n'est pas
Pas un paquet npm unique à importer d'après le README : les composants se récupèrent depuis le site. Pas de documentation d'API dans le README.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : composants front-end décoratifs, sans rapport avec un travail data, IA ou MLOps (sauf pour habiller un tableau de bord).

