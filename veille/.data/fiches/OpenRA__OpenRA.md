---
schema: 1
depot: OpenRA/OpenRA
source_readme_sha: 1bec5138e3033212
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# OpenRA/OpenRA

> **Moteur libre de stratégie en temps réel** reproduisant les premiers jeux Westwood.

## Le problème
Les anciens Command & Conquer et Dune 2000 tournent mal aujourd'hui et se modifient difficilement.

## Ce que ça fait vraiment
Fournit un moteur C# (simulation d'acteurs, réseau, rendu, scripts) et des mods jouables.
Les règles sont en YAML, les missions scriptées en Lua.
Un serveur dédié, un lanceur et un outil en ligne de commande sont construits.
Les fichiers des jeux d'origine sont récupérés à l'installation.

## Comment c'est branché
```mermaid
flowchart TD
  LAU["OpenRA.Launcher"] --> GAME["OpenRA.Game"]
  SRV["OpenRA.Server"] --> GAME
  GAME --> COM["OpenRA.Mods.Common"]
  MODS["mods : YAML et Lua"] --> COM
  CNC["OpenRA.Mods.Cnc"] --> COM
  GAME --> PLT["OpenRA.Platforms.Default"]
```

## Essayer
Aucune commande documentée dans le README ; voir INSTALL.md et le site.

## Coût et pièges
Gratuit, GPL-3.0. EA ne cautionne ni ne soutient le projet.

## Ce que ce n'est pas
Pas un moteur de jeu généraliste.
Pas un produit officiel ; le document d'architecture interne est signalé comme dépassé.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer pour ton métier, car c'est un jeu ; intéressant seulement comme environnement de simulation à étudier, sans interface d'apprentissage documentée.

