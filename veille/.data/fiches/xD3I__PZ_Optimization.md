---
schema: 1
depot: xD3I/PZ_Optimization
source_readme_sha: eebbb55c8cb54296
ecrite_le: 2026-12-22
nature: extension
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence non déclarée]
verdict: surveiller
---

# xD3I/PZ_Optimization

> **Surcharges de classes pour fluidifier Project Zomboid, avec banc de mesure reproductible.**

## Le problème
Le jeu saccade en voiture, sous orage ou face à une horde.

## Ce que ça fait vraiment
Remplace des classes par un agent Java sans modifier `projectzomboid.jar`, chaque changement ayant un interrupteur.
Ajoute éclairage voxel et options graphiques.
L'auteur mesure jusqu'à 107 puis 663 images par seconde sur une machine haut de gamme.
Refuse de s'appliquer à une autre révision du jeu.

## Comment c'est branché
```mermaid
flowchart TD
  OVR["src/overrides"] --> OPT["src/pzopt"]
  LUA["src/lua"] --> OPT
  OPT --> BLD["scripts/build.sh"]
  BLD --> INS["install.sh et install.ps1"]
  INS --> LAU["launcher"]
  HAR["harness"] --> LAU
```

## Essayer
```bash
curl -fsSL https://github.com/xD3I/PZ_Optimization/releases/latest/download/install.sh | bash
```

## Coût et pièges
Option de lancement Steam requise sous Windows et macOS, à retirer avant désinstallation sinon le jeu ne démarre plus.
Le script est exécuté depuis Internet ; mods et multijoueur non testés.

## Ce que ce n'est pas
Pas un simple mod Workshop : l'abonnement seul ne suffit pas.
Les sources surchargées dérivent du jar du jeu et aucune licence n'est déclarée.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À surveiller pour la méthode : profilage, p99 et banc rejoué chaque jour sont transposables à un benchmark d'inférence.

