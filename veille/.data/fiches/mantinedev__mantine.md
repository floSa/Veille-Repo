---
schema: 1
depot: mantinedev/mantine
source_readme_sha: ed3f723d83c74199
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# mantinedev/mantine

> **Bibliothèque** React de composants et hooks pour construire des interfaces web complètes.

## Le problème
Assembler formulaires, modales, graphiques et notifications à partir de briques éparses coûte du temps.

## Ce que ça fait vraiment
`@mantine/core` offre plus de cent composants, `@mantine/hooks` des hooks d'état et d'interface.
Des paquets ajoutent formulaires, graphiques fondés sur recharts, notifications et centre de commandes.
D'autres couvrent texte riche, dépôt de fichiers, carrousel et calendrier d'événements.
Sites de documentation et Storybook sont dans le monorepo.

## Comment c'est branché
```mermaid
flowchart TD
  M["packages/@mantine"] --> D["apps/mantine.dev"]
  M --> S[".storybook"]
  DO["packages/@docs"] --> D
  T["mantine-tests"] --> J["jest.config.ts"]
  SC["scripts"] --> M
```

## Essayer
Aucune commande documentée dans le README : il renvoie au site de documentation.

## Coût et pièges
Gratuit, MIT. Suppose une application React et sa chaîne Node.

## Ce que ce n'est pas
Pas un cadre d'application ni un générateur d'écrans.
Inutile hors de React.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Pertinent quand un tableau de bord IA dépasse Streamlit et passe en React : composants et graphiques réunis.

