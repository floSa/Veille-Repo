---
schema: 1
depot: OpenRCT2/OpenRCT2
source_readme_sha: 07cead9cc35e45ed
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: payant
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# OpenRCT2/OpenRCT2

> **Réimplémentation libre** de RollerCoaster Tycoon 2, pour joueurs sur plateformes modernes.

## Le problème
Le jeu d'origine, écrit en assembleur x86, est mal adapté aux systèmes actuels et peu extensible.

## Ce que ça fait vraiment
Le moteur gère scénarios, bac à sable, édition et multijoueur coopératif.
Les actions du joueur modifient l'état du parc, ensuite rendu par plusieurs moteurs graphiques.
Un moteur de scripts charge des plug-ins, et des rejeux sont gérés.

## Comment c'est branché
```mermaid
flowchart TD
  IN["InputManager.cpp"] --> WM["WindowManager.cpp"]
  WM --> AR["GameActionRunner.cpp"]
  AR --> GS["GameState.cpp"]
  OM["ObjectManager.cpp"] --> GS
  SE["ScriptEngine.cpp"] --> GS
  GS --> DE["Drawing Engine"]
```

## Essayer
Aucune commande documentée : installer depuis le site, Flathub ou un paquet de la distribution.

## Coût et pièges
Le jeu exige les fichiers originaux de RollerCoaster Tycoon 2, à acheter sur Steam ou GOG.
Licence GPL-3.0 à respecter en cas de réutilisation.

## Ce que ce n'est pas
Ce n'est pas un jeu gratuit et autonome.
Ni un simulateur généraliste réutilisable tel quel.

## Alternatives
- OpenTTD/OpenTTD : pour Transport Tycoon plutôt que les parcs d'attractions.
- OpenLoco/OpenLoco : pour Locomotion du même auteur.
- OpenRA/OpenRA : pour le jeu de stratégie Red Alert.

## Pour toi
Ignorer : c'est un jeu, sans apport pour la data ou l'IA hormis un éventuel terrain d'expérimentation non documenté.

