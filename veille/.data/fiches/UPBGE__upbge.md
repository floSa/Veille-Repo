---
schema: 1
depot: UPBGE/upbge
source_readme_sha: 4029bbce588ac34c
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

# UPBGE/upbge

> **Fork** de Blender conservant et améliorant son moteur de jeu, pour créateurs 3D.

## Le problème
Blender a supprimé son moteur de jeu à partir de la version 2.8.

## Ce que ça fait vraiment
Maintient le moteur de jeu dans Blender, avec la physique Bullet, l'audio Audaspace et un lecteur autonome, en fusionnant régulièrement les évolutions officielles.

## Comment c'est branché
```mermaid
flowchart TD
  CR["source/creator"] --> B["source/blender"]
  B --> G["source/gameengine"]
  G --> P["source/blenderplayer"]
  G --> BU["extern/bullet2"]
  G --> AU["extern/audaspace"]
  B --> CY["intern/cycles"]
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Gratuit ; équipe de bénévoles. Compiler un fork de Blender est long.

## Ce que ce n'est pas
Pas le Blender officiel, qui n'a plus de moteur de jeu.

## Alternatives
non documenté

## Pour toi
À ignorer, sauf simulation interactive en 3D : pour de la donnée synthétique, le besoin d'un moteur de jeu reste à prouver.

