---
schema: 1
depot: wofsauge/External-Item-Descriptions
source_readme_sha: ae98f05b072247cf
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence non déclarée]
verdict: ignorer
---

# wofsauge/External-Item-Descriptions

> **Mod** affichant les descriptions d'objets dans The Binding of Isaac: Rebirth, pour les joueurs.

## Le problème
Les effets des objets du jeu ne sont pas expliqués en cours de partie.
Il faut consulter un wiki à côté.

## Ce que ça fait vraiment
Affiche les descriptions des objets, breloques, cartes, pilules et certaines salles.
Indique type, charges, transformations et recettes du Bag of Crafting ; des détails supplémentaires demandent REPENTOGON.
Prend en charge plus de 17 langues, une API pour les autres mods et l'affichage basculé par F2.

## Comment c'est branché
```mermaid
flowchart TD
  A["main.lua"] --> B["eid_config.lua"]
  A --> D["features/eid_data.lua"]
  A --> E["features/eid_language_manager.lua"]
  A --> G["features/eid_bagofcrafting.lua"]
  E --> I["descriptions/rep/en_us.lua"]
  A --> M["resources/gfx"]
```

## Essayer
Aucune commande documentée : abonnement sur le Steam Workshop, ou installation manuelle du mod.

## Coût et pièges
Gratuit, mais le jeu et ses DLC sont requis. Des versions distinctes existent selon les DLC possédés.
Aucune licence déclarée : réutilisation du code à vérifier.

## Ce que ce n'est pas
Pas un mod de contenu : il n'ajoute pas d'objets.
Pas utilisable hors du jeu.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : mod de jeu vidéo en Lua, sans apport pour un travail data ou IA.

