---
schema: 1
depot: Confetti3/SF4-Ember-Netplay
source_readme_sha: 225efc1d11e3222a
ecrite_le: 2026-12-22
nature: extension
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: []
verdict: ignorer
---

# Confetti3/SF4-Ember-Netplay

> **Ajoute le rollback en ligne à Ultra Street Fighter IV sur Steam.**

## Le problème
Le jeu en ligne d'origine n'offre pas de rollback.
Jouer à plusieurs dans une même salle est limité.

## Ce que ça fait vraiment
Salons jusqu'à 16 personnes, avec file d'attente, spectateurs et chat.
Entraînement avec compteur d'images, replays et tournois.
Relais automatique quand la connexion directe échoue.

## Comment c'est branché
```mermaid
flowchart TD
  UI["src/ui"] --> NET["src/netplay"]
  HOOK["src/sf4e"] --> NET
  NET --> RUST["rust/sf4-net"]
  RUST --> SRV["server/ember"]
  SRV --> ROOMS["server/ember-rooms"]
  CM["CMakeLists.txt"] --> HOOK
```

## Essayer
Aucune commande documentée dans le README : installer le setup.exe puis lancer `Launcher.exe`.

## Coût et pièges
Windows 10 x64 et ta propre copie du jeu. Tous les joueurs d'une salle doivent avoir la même version, et l'antivirus peut signaler l'outil.

## Ce que ce n'est pas
Portage non officiel de sf4e, sans lien avec Capcom ni Valve.
Le README le dit encore expérimental.

## Alternatives
Aucune citée ; sf4e est le projet d'origine.

## Pour toi
À ignorer : outil de jeu.

