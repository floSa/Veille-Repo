---
schema: 1
depot: ThirteenAG/WidescreenFixesPack
source_readme_sha: ad8aca9ac6f64576
ecrite_le: 2026-12-22
nature: extension
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: ignorer
---

# ThirteenAG/WidescreenFixesPack

> **Plugins qui ajoutent le grand écran et des correctifs à d'anciens jeux PC.**

## Le problème
De vieux jeux affichent mal en grand écran et gardent leurs bogues.

## Ce que ça fait vraiment
Il fournit des plugins .asi à copier dans le dossier du jeu.
Un code partagé plus un dossier par jeu sont compilés via Premake5.
Des textures, textes et données accompagnent les publications.

## Comment c'est branché
```mermaid
flowchart TD
  PM["premake5.lua"] --> SH["source/Shared"]
  SH --> G3["source/GTA3.FusionFix"]
  SH --> GV["source/GTAVC.FusionFix"]
  TEX["textures"] --> DATA["data"]
  G3 --> TOOL["tools/packaging"]
  DATA --> TOOL
```

## Essayer
```bash
premake5 vs2022
```

## Coût et pièges
Windows et Visual Studio pour compiler ; incompatible avec XP sans recompilation.
Les plugins s'exécutent dans le processus du jeu.

## Ce que ce n'est pas
Pas un jeu ni un lanceur : il faut posséder chaque jeu. Désinstaller revient à supprimer les fichiers.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer, car c'est du confort pour vieux jeux, sans rapport avec ton métier.

