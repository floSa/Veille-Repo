---
schema: 1
depot: kgar/foundry-vtt-tidy-5e-sheets
source_readme_sha: d9b59d3783aa1866
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# kgar/foundry-vtt-tidy-5e-sheets

> **Module Foundry VTT** offrant des feuilles de personnage D&D 5e plus lisibles et extensibles.

## Le problème
Les feuilles par défaut organisent mal inventaire, sorts et actions en partie.

## Ce que ça fait vraiment
Remplace les feuilles de personnages, monstres, véhicules, groupes, rencontres et objets.
Tri, filtres, sections personnalisées et thèmes.
Écrit en Svelte et TypeScript, avec une API pour les autres modules.

## Comment c'est branché
```mermaid
flowchart TD
V["vite.config.ts"] --> M["src/main.svelte.ts"]
M --> S["src/sheets"]
S --> C["src/components"]
S --> R["src/runtime"]
M --> F["src/features"]
MJ["public/module.json"] --> L["public/lang"]
```

## Essayer
Aucune commande : installer depuis Foundry avec l'URL de `module.json` des releases.

## Coût et pièges
Foundry VTT et le système dnd5e requis ; la version doit suivre celle du système.
Certains modules premium exigent un module de compatibilité.

## Ce que ce n'est pas
Pas un fourre-tout pour toutes les fonctions.
Pas autonome hors Foundry.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer, sauf rôliste sur Foundry, car rien ne sert au travail data.

