---
schema: 1
depot: jynew/jynew
source_readme_sha: 8901e0f2fc93f9ad
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# jynew/jynew

> **Cadre Unity de RPG wuxia rendant hommage à un classique, pour créer des mods.**

## Le problème
Recréer un RPG tactique et le rendre modifiable demande cartes, combats, scripts et éditeurs.
Un moddeur ne veut pas tout reconstruire.

## Ce que ça fait vraiment
Reconstitue le déroulement de Heroes of Jin Yong avec combats au tour par tour.
Scénarios en Lua ou graphe visuel, données en ScriptableObject, ressources en AssetBundle.
Propose un lanceur de mods, des mods d'exemple et le Workshop ; projet déclaré terminé.

## Comment c'est branché
```mermaid
flowchart TD
  PK["jyx2/Packages/manifest.json"] --> PS["jyx2/ProjectSettings"]
  TAP["jyx2/TapSdkFiles"] --> PS
  IFIX["jyx2/IFixToolKit"] --> PS
  TL["jyx2/Tools"] --> PS
  LIC["COMMUNITY_LICENSE_FOR_JYX2"] --> ROOT["LICENSE"]
```

## Essayer
Aucune commande documentée dans le README ; il renvoie au manuel développeur et aux téléchargements.

## Coût et pièges
Usage commercial interdit et actifs inutilisables hors projet, malgré la mention MIT.
Odin, GPU Instancer, Rewired et des effets de l'Asset Store sont à acheter soi-même.

## Ce que ce n'est pas
Pas un modèle librement réutilisable.
Le projet est achevé : ne pas attendre de nouvelles fonctions.

## Alternatives
- kyscpp : projet de référence cité, à consulter pour une autre implémentation.

## Pour toi
À ignorer : jeu et contraintes de licence fortes, sans apport pour la data ou le MLOps.

