---
schema: 1
depot: wiremod/wire
source_readme_sha: acf486778552cc3a
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [matière insuffisante]
verdict: ignorer
---

# wiremod/wire

> **Addon Garry's Mod** ajoutant des entités programmables reliées par des fils.

## Le problème
Le jeu de base ne permet pas de créer des circuits ni des machines programmables.

## Ce que ça fait vraiment
Ajoute des entités câblables, des outils et des effets.
Fournit des scripts d'exemple Expression2 et des puces GPU et CPU.
Disponible en version stable et canary sur le Workshop.

## Comment c'est branché
```mermaid
flowchart TD
  A["autorun/wire_load.lua"] --> W["lua/wire"]
  W --> E["lua/entities"]
  E --> M["models"]
  E --> S["sound"]
  P["lua/weapons"] --> W
  X["data_static/expression2"] --> E
```

## Essayer
Dans `steamapps/common/Garrysmod/garrysmod/addons` :
```bash
git clone https://github.com/wiremod/wire
```

## Coût et pièges
Demande Garry's Mod, jeu payant. L'installation par le Workshop évite git.

## Ce que ce n'est pas
Pas un jeu autonome ni un outil d'électronique réelle. Les extras sont dans un dépôt séparé.

## Alternatives
Aucune nommée : AdvDupe2 et Wire Extras sont des compléments.

## Pour toi
Ignorer : modding de jeu, sans rapport avec ton métier.

