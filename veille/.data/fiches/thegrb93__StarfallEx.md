---
schema: 1
depot: thegrb93/StarfallEx
source_readme_sha: fe921fc56b3d0867
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier, matière insuffisante]
verdict: ignorer
---

# thegrb93/StarfallEx

> **Environnement de script Lua sandboxé pour Garry's Mod, destiné aux créateurs en jeu.**

## Le problème
Exécuter des scripts de joueurs dans un jeu expose le serveur.
Il faut limiter ce que ces scripts peuvent appeler.

## Ce que ça fait vraiment
L'éditeur envoie le code au préprocesseur puis à `instance.lua`.
Seules les bibliothèques autorisées par les permissions sont exposées.
Des entités comme le processeur et l'écran portent les scripts.

## Comment c'est branché
```mermaid
flowchart TD
  ED["editor/editor.lua"] --> PRE["preprocessor.lua"]
  PRE --> INS["instance.lua"]
  PERM["permissions/core.lua"] --> INS
  INS --> LIB["libs_sh, libs_cl, libs_sv"]
  PROC["starfall_processor"] --> INS
```

## Essayer
```bash
git clone https://github.com/thegrb93/StarfallEx "C:\path\to\Steam\steamapps\common\GarrysMod\garrysmod\addons\starfallex"
```

## Coût et pièges
Gratuit, mais il faut Garry's Mod. L'abonnement via le Workshop est la première méthode proposée.

## Ce que ce n'est pas
Ce n'est pas un interpréteur Lua autonome.
Le README ne décrit pas les garanties du sandbox.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : outil de jeu, au mieux un exemple de sandbox Lua.

