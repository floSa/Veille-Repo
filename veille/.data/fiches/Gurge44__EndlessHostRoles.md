---
schema: 1
depot: Gurge44/EndlessHostRoles
source_readme_sha: 4784799608880227
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# Gurge44/EndlessHostRoles

> **Mod Among Us** ajoutant des centaines de rôles, installé seulement chez l'hôte.

## Le problème
Les parties d'Among Us se répètent avec les seuls rôles de base.
Imposer un mod à tous les joueurs freine les parties.

## Ce que ça fait vraiment
Ajoute plus de 450 rôles et modificateurs et 16 modes de jeu.
Se greffe sur le code du jeu par des patchs BepInEx ; chaque rôle hérite d'une classe commune.
Offre des commandes de discussion et des droits VIP, modérateur et administrateur.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["Main.cs"] --> PAT["Patches"]
  MAIN --> CR["CustomRoles.cs"]
  CR --> RB["Roles/RoleBase.cs"]
  RB --> RS["Roles/Standard"]
  MOD["Modules"] --> RB
  MAIN --> GM["Gamemodes"]
```

## Essayer
Aucune commande documentée : suivre le guide manuel du wiki ou la vidéo, puis remplacer `EHR.dll` dans `BepInEx/plugins` pour les versions de test.

## Coût et pièges
Demande Among Us sur PC et BepInEx. Gratuit, sans compte.
Peut casser à chaque mise à jour du jeu.

## Ce que ce n'est pas
Pas une triche selon l'auteur, mais un ajout de rôles.
Non affilié à Innersloth.

## Alternatives
Aucune citée dans le README.

## Pour toi
Ignorer : contenu de jeu vidéo, sans intérêt pour la data ou le MLOps.

