---
schema: 1
depot: KristalTeam/Kristal
source_readme_sha: 44da8ff5c9f502e6
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# KristalTeam/Kristal

> **Moteur de fangame DELTARUNE** en Lua avec LÖVE, pour créer mondes et combats.

## Le problème
Recréer les systèmes de combat et d'exploration de DELTARUNE à partir de zéro demande beaucoup de travail.

## Ce que ça fait vraiment
`main.lua` lance `src/kristal.lua`, qui charge le moteur et les données (objets, sorts, acteurs).
Des mods partent de `mod_template` ou de `mods/example` pour surcharger ces éléments.
Des configurations par chapitre sont fournies.

## Comment c'est branché
```mermaid
flowchart TD
  MA["main.lua"] --> KR["src/kristal.lua"]
  KR --> EN["src/engine"]
  EN --> UT["src/utils"]
  KR --> IT["data/items"]
  KR --> AC["data/actors"]
  MT["mod_template"] --> EX["mods/example"]
  EX --> KR
```

## Essayer
Aucune commande documentée : suivre la page de téléchargement et le wiki.

## Coût et pièges
Gratuit, nécessite LÖVE. Lire la section de téléchargement avant de récupérer le moteur.

## Ce que ce n'est pas
Pas un jeu officiel ni un moteur généraliste.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : moteur de jeu amateur, sans lien avec un travail data ou IA.

