---
schema: 1
depot: Quenty/NevermoreEngine
source_readme_sha: d6a16eae04688a62
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node, service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# Quenty/NevermoreEngine

> **Monorepo de paquets** Luau réutilisables pour développer des jeux Roblox.

## Le problème
Chaque jeu Roblox réécrit nettoyage de connexions, promesses, caméra ou sauvegarde de données.

## Ce que ça fait vraiment
Publie 278 paquets sur npm : Maid, Rx, Binder, Signal, Promise, Octree, Blend, DataStore, Camera.
Les paquets se synchronisent dans Roblox avec rojo.
Des outils CLI et des plugins Studio relient la ligne de commande à Roblox Studio pour construire, tester et déployer.

## Comment c'est branché
```mermaid
flowchart TD
  W["pnpm-workspace.yaml"] --> P1["src/datastore"]
  W --> T1["tools/nevermore-cli"]
  L["lerna.json"] --> P1
  P1 --> P3["src/saveslot"]
  T1 --> T2["tools/studio-bridge"]
  T2 --> G1["studio-bridge-plugin"]
  P2["src/camera"] --> P5["src/metricutils"]
```

## Essayer
```bash
npm install @quenty/maid
```

## Coût et pièges
Gratuit, MIT. Demande Roblox Studio et rojo. Les paquets proches d'une fonction de jeu complète se copient mal hors de l'écosystème.

## Ce que ce n'est pas
Pas un moteur de jeu malgré son nom. Pas utilisable comme paquets JavaScript : le code est en Luau.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : développement Roblox, sans lien avec la data ou l'IA.

