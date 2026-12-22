---
schema: 1
depot: OhKannaDuh/BOCCHI
source_readme_sha: 36370f78a0620c1e
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# OhKannaDuh/BOCCHI

> **Plugin Dalamud d'assistance et d'automatisation** d'Occult Crescent, pour joueurs de Final Fantasy XIV.

## Le problème
Suivre les événements, atteindre les coffres et répéter les combats dans la zone prend du temps.

## Ce que ça fait vraiment
Affiche les FATE et rencontres critiques avec trajets et téléportations.
Peut jouer la zone en autopilote : déplacements, combats, chasse aux coffres, farm de monstres.
Affiche des statistiques de session.

## Comment c'est branché
```mermaid
flowchart TD
  PLG["BOCCHI/Plugin.cs"] --> AUTO["Automator.cs"]
  AUTO --> TRE["TreasureHunterService.cs"]
  AUTO --> MOB["MobFarmerService.cs"]
  AUTO --> WORLD["FateRepository.cs"]
  WORLD --> COM["Data/Zones"]
  TRE --> API["coffer-api/src/index.ts"]
```

## Essayer
Aucune commande shell documentée : on ajoute l'URL du dépôt dans Dalamud, puis on tape /bocchi en jeu.

## Coût et pièges
Dépend d'autres plugins (vnavmesh, Lifestream, rotation de combat). L'automatisation d'un jeu en ligne peut exposer le compte ; le README n'en dit rien.

## Ce que ce n'est pas
Ce n'est pas un outil officiel du jeu.
Ce n'est pas autonome sans les plugins requis.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : bot de jeu vidéo, sans apport data ou IA et avec un risque pour le compte.

