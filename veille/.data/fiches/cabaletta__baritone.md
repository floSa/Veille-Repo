---
schema: 1
depot: cabaletta/baritone
source_readme_sha: 46807c6c5c9c4e4d
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# cabaletta/baritone

> **Bot de navigation** pour Minecraft, utilisable aussi comme bibliothèque Java.

## Le problème
Se déplacer et miner sur de longues distances dans Minecraft est répétitif.

## Ce que ça fait vraiment
Calcule des chemins et les suit : `#goto`, `#mine`, `#stop`, vol en elytra.
Expose une API Java dans le paquet baritone.api.
Versions pour Forge, Fabric et NeoForge.

## Comment c'est branché
```mermaid
flowchart TD
  MC["Client Minecraft"] --> LM["src/launch : mixins"]
  LM --> CE["src/main : moteur"]
  API["src/api"] --> CE
  FG["forge"] --> CE
  FB["fabric"] --> CE
```

## Essayer
Commandes à taper dans le chat du jeu :
```bash
#goto 1000 500
#mine diamond_ore
#stop
```

## Coût et pièges
Besoin réel : Minecraft Java. LGPL-3.0 à respecter si tu l'intègres.
Beaucoup de serveurs interdisent les bots.

## Ce que ce n'est pas
Pas un agent appris par IA : c'est de la recherche de chemin. Hors baritone.api, rien n'est supporté.

## Alternatives
Aucune nommée comme remplacement ; MineBot est son prédécesseur.

## Pour toi
Ignorer : terrain de jeu, au mieux une curiosité sur la recherche de chemin.

