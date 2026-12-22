---
schema: 1
depot: utkarshdalal/GameNative
source_readme_sha: f94532956e023dad
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence copyleft, télémétrie]
verdict: ignorer
---

# utkarshdalal/GameNative

> **Application Android** qui exécute localement les jeux PC possédés sur Steam, Epic et GOG.

## Le problème
Jouer à sa bibliothèque PC sur mobile passe d'ordinaire par le streaming.

## Ce que ça fait vraiment
Se connecte aux boutiques, télécharge les jeux et les lance dans des conteneurs de compatibilité.
Synchronise les sauvegardes dans le cloud et applique des configurations connues.
Gère manettes, tactile et contenus additionnels.

## Comment c'est branché
```mermaid
flowchart TD
  ACT["MainActivity.kt"] --> ST["SteamService.kt"]
  ST --> DL["GameDownloadService.kt"]
  ST --> DB["PluviaDatabase.kt"]
  ACT --> CT["ContainerStorageManager.kt"]
  BT["SteamBootstrap.kt"] --> PR["proot"]
  PR --> VK["Rendu Vulkan"]
```

## Essayer
Aucune commande documentée : installer l'APK de la dernière version, se connecter et installer un jeu.

## Coût et pièges
Il faut posséder les jeux et un compte de boutique. Tous ne fonctionnent pas.
Statistiques PostHog anonymes, en partie obligatoires (lancements, FPS, configuration).

## Ce que ce n'est pas
Ni du cloud gaming ni une source de jeux gratuits.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer, car c'est un usage ludique sans lien avec ton métier.

