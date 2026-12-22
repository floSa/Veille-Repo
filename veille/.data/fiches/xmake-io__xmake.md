---
schema: 1
depot: xmake-io/xmake
source_readme_sha: a261f6708ff512d2
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# xmake-io/xmake

> **Outil de build en Lua** avec gestionnaire de paquets intégré, surtout pour C et C++.

## Le problème
Configurer un projet C/C++ multiplateforme et ses dépendances avec CMake demande beaucoup de cérémonie.

## Ce que ça fait vraiment
Un fichier `xmake.lua` déclare cibles et dépendances ; les paquets sont téléchargés et compilés.
Compile aussi CUDA, Zig, pilotes Windows et applications Darwin.
Cache de build local ou distant, compilation distribuée et génération de projets IDE.
Un petit noyau C embarque Lua et charge modules, règles et modèles.

## Comment c'est branché
```mermaid
flowchart TD
  SRC["core/src"] --> MAIN["xmake/core main.lua"]
  MAIN --> MOD["xmake/modules"]
  MOD --> RUL["xmake/rules"]
  MOD --> TPL["xmake/templates"]
  TEST["tests/run.lua"] --> MOD
```

## Essayer
```bash
curl -fsSL https://xmake.io/shget.text | bash
xmake
xmake run console
xmake project -k compile_commands
```

## Coût et pièges
Gratuit ; il faut un compilateur. L'installation passe par un script distant exécuté directement : le lire avant.
Les paquets sont récupérés du réseau au moment du build.

## Ce que ce n'est pas
Pas le standard de l'écosystème : les projets tiers livrent surtout du CMake.
Les comparatifs de vitesse viennent du projet lui-même.

## Alternatives
Aucune alternative détaillée ; Ninja et CMake, cités dans le banc d'essai, sont les références.

## Pour toi
À surveiller si tu écris des extensions C++ ou CUDA à toi, où les dépendances intégrées font gagner du temps.

