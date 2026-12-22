---
schema: 1
depot: awgil/ffxiv_bossmod
source_readme_sha: 72076c8e210c4e5a
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# awgil/ffxiv_bossmod

> **Plugin FFXIV avec radar de boss, rotation automatique et déplacement par IA.**

## Le problème
Les combats de boss demandent de reconnaître les attaques, se placer et enchaîner les compétences au bon moment.

## Ce que ça fait vraiment
Affiche une mini-carte avec positions et zones d'effet, annonce les mécaniques, exécute des rotations, planifie les temps de recharge et déplace le personnage vers les zones sûres. Chaque combat a son module ; les modules se désactivent un à un.

## Comment c'est branché
```mermaid
flowchart TD
  CORE["BossMod/"] --> BM["BossModule AIHints"]
  COMP["Components/"] --> MODS["BossMod.Modules/"]
  BM --> MODS
  BM --> AR["BossMod.Autorotation/"]
  AR --> AQ["ActionQueue/"]
  CORE --> REP["Replay/"]
```

## Essayer
Aucune commande shell documentée : ajouter `https://puni.sh/api/repository/veyn` aux dépôts Dalamud, installer Boss Mod, puis `/vbm` dans le jeu.

## Coût et pièges
Compte FFXIV et Dalamud. L'automatisation du jeu expose vraisemblablement à une sanction par l'éditeur ; le README n'en parle pas.

## Ce que ce n'est pas
Ce n'est pas un outil officiel. L'IA suit des règles par combat, elle n'est pas un modèle entraîné.

## Alternatives
Aucune nommée : AutoDuty le complète, sans le remplacer.

## Pour toi
Ignorer, car c'est de l'automatisation de jeu en ligne, avec un risque de compte et aucun apport data.

