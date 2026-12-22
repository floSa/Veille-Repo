---
schema: 1
depot: clshortfuse/renodx
source_readme_sha: a4497fc204ddc628
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# clshortfuse/renodx

> **Boîte à outils** de mods graphiques pour jeux DirectX, fondée sur les add-ons ReShade.

## Le problème
Modifier le rendu d'un jeu oblige souvent à patcher son exécutable, version par version.
RenoDX passe par le système d'add-ons de ReShade pour éviter cela.

## Ce que ça fait vraiment
Remplace des shaders, injecte des tampons, ajoute des surcouches, améliore swapchains et textures, et écrit les réglages sur disque.
Fournit un limiteur d'images par seconde, un kit développeur et un décompilateur Shader Model 6.0+.
Chaque jeu pris en charge a son mod dans `src/games`, bâti sur des utilitaires communs.

## Comment c'est branché
```mermaid
flowchart TD
  CM["CMakeLists.txt"] --> COMP["assemble_shader.cpp"]
  COMP --> SH["src/shaders"]
  UT["src/utils"] --> GM["src/games"]
  SH --> GM
  INC["include/streamline_v1"] --> UT
  TST["test/"] --> UT
  GM --> WEB["src/web"]
```

## Essayer
Aucune commande documentée. Les mods sont listés sur la page « Mods » du projet.

## Coût et pièges
Gratuit ; nécessite ReShade et un jeu DirectX. La compatibilité est annoncée comme probable, pas garantie.
119 issues ouvertes au catalogue.

## Ce que ce n'est pas
Ce n'est pas un moteur de jeu ni un réglage universel : chaque titre demande son mod.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Hors champ data et IA : intéressant seulement si tu fais du rendu graphique ou joues sur PC.

