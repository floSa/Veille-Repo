---
schema: 1
depot: azerothcore/azerothcore-wotlk
source_readme_sha: c2176d46d470c2f0
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# azerothcore/azerothcore-wotlk

> **Serveur MMORPG en C++ reproduisant WoW 3.3.5a, pour créer des serveurs privés modulaires.**

## Le problème
Héberger un monde de jeu persistant compatible avec ce client demande un serveur complet : authentification, cartes, combats, quêtes.
L'écrire soi-même est hors de portée.

## Ce que ça fait vraiment
Fournit un serveur d'authentification et un serveur de monde adossés à une base de données.
Simule joueurs, objets, cartes, quêtes et butin.
S'étend par modules communautaires ; les changements passent en intégration continue avant fusion.

## Comment c'est branché
```mermaid
flowchart TD
  J["Joueur"] --> AUTH["authserver/Main.cpp"]
  J --> WORLD["worldserver/Main.cpp"]
  WORLD --> MAP["MapMgr.h"]
  WORLD --> MOD["modules"]
  WORLD --> DB["DatabaseEnv.h"]
  SAVE["PlayerStorage.cpp"] --> DB
```

## Essayer
Aucune commande documentée dans le README ; l'installation est décrite dans le wiki externe.

## Coût et pièges
Compilation C++ et base de données à administrer ; besoins matériels non documentés.
Exploiter un serveur privé de World of Warcraft pose une question juridique vis-à-vis de Blizzard, que le README n'aborde pas.

## Ce que ce n'est pas
Pas un jeu prêt à jouer : ni client ni ressources Blizzard dans ce que décrit le README.
Pas un moteur de jeu généraliste.

## Alternatives
Aucune citée dans le README comme choix concurrent ; MaNGOS, TrinityCore et SunwellCore sont mentionnés comme origines du code.

## Pour toi
À ignorer pour la data et l'IA ; seul un terrain d'expérimentation d'agents dans un monde persistant justifierait le détour.

