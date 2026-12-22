---
schema: 1
depot: FAForever/fa
source_readme_sha: 2b93fc5067370264
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [compte à créer]
cout: payant
maturite: éprouvé
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# FAForever/fa

> **Patch communautaire** de Supreme Commander Forged Alliance, pour les joueurs de ce jeu.

## Le problème
Le jeu d'origine n'est plus entretenu par son éditeur selon l'usage que la communauté veut en faire.
Il manque un client, des cartes, des mods et du matchmaking à jour.

## Ce que ça fait vraiment
Contient le code Lua et les ressources du patch : simulation, interface, IA et blueprints d'unités.
Les fichiers init chargent les hooks de session, qui lancent la simulation et l'interface.
La communauté fournit à côté un client, un backend et un site.

## Comment c'est branché
```mermaid
flowchart TD
  A["init.lua et init_shared.lua"] --> B["schook/lua SessionInit et SimSync"]
  B --> C["lua/sim"]
  B --> D["lua/ui"]
  C --> E["lua/AI et lua/aibrains"]
  C --> F["units blueprints"]
  F --> G["projectiles"]
```

## Essayer
Aucune commande documentée : on s'inscrit sur le site, on prouve la possession du jeu via Steam ou GOG, puis on installe le client.

## Coût et pièges
Il faut acheter Supreme Commander: Forged Alliance et créer un compte.
Aucune licence déclarée : la réutilisation du code n'est pas autorisée par défaut.

## Ce que ce n'est pas
Ce n'est pas un jeu autonome ni un moteur libre : le moteur reste celui du jeu commercial.
La campagne coopérative vit dans des dépôts séparés.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Hors du champ data et IA ; à la rigueur un terrain de lecture pour une IA de jeu en Lua, mais sans licence claire, donc à ignorer.

