---
schema: 1
depot: ZeroK-RTS/Zero-K
source_readme_sha: 6597bdae6c22e7e5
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

# ZeroK-RTS/Zero-K

> **Jeu de stratégie temps réel** libre, à projectiles physiques, sur le moteur Spring.

## Le problème
Les jeux de stratégie commerciaux sont fermés et peu modifiables.
Ici, tout le comportement du jeu est lisible et modifiable.

## Ce que ça fait vraiment
Le dépôt contient uniquement le module de jeu, scripté en Lua.
Les fiches d'unités et d'armes sont animées par les gadgets de LuaRules ; l'interface vit dans LuaUI.
Le lobby, les sources graphiques et les outils sont dans d'autres dépôts.

## Comment c'est branché
```mermaid
flowchart TD
  modinfo["modinfo.lua"] --> gamedata["gamedata"]
  gamedata --> units["units"]
  units --> weapons["weapons"]
  units --> rules["LuaRules/Gadgets"]
  ui["LuaUI/Widgets"] --> rules
  rules --> scripts["scripts d'animation"]
  units --> obj["Objects3d"]
```

## Essayer
Aucune commande documentée. Pour jouer, télécharger le lobby depuis zero-k.info.

## Coût et pièges
Gratuit, GPL-2.0. Le dépôt seul ne suffit pas à lancer une partie.

## Ce que ce n'est pas
Ce n'est pas un moteur de jeu : c'est Spring qui exécute.
Ce n'est pas un environnement d'apprentissage pour agents, rien de tel n'est documenté.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer pour le métier, car c'est un jeu et aucune interface pour l'IA n'est décrite.

