---
schema: 1
depot: SubnauticaNitrox/Nitrox
source_readme_sha: 1351384da2b7a502
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# SubnauticaNitrox/Nitrox

> **Mod** open source qui ajoute le multijoueur au jeu Subnautica.

## Le problème
Subnautica se joue seul : impossible d'explorer ou de construire à plusieurs sans modification.

## Ce que ça fait vraiment
Synchronise déplacements, objets, construction de bases, énergie, véhicules et discussion.
D'après le code, des patchs injectés dans le jeu traduisent les actions en paquets envoyés à un serveur qui tient l'état du monde.
Un lanceur facilite le démarrage.

## Comment c'est branché
```mermaid
flowchart TD
  NL["Nitrox.Launcher"] --> NP["NitroxPatcher/Patches"]
  NP --> NC["NitroxClient/GameLogic"]
  NC --> NCC["NitroxClient/Communication"]
  NCC --> PK["Nitrox.Model.Subnautica/Packets"]
  PK --> NS["Nitrox.Server.Subnautica"]
```

## Essayer
Aucune commande documentée. Télécharger la dernière version sur le site de Nitrox.

## Coût et pièges
Gratuit, mais il faut posséder Subnautica.
Le README qualifie le mod de stade très précoce.

## Ce que ce n'est pas
Pas un produit officiel du jeu ni une expérience sans bogues.
Le suivi des problèmes passe surtout par Discord.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : mod de jeu vidéo sans lien avec la donnée ou le ML.

