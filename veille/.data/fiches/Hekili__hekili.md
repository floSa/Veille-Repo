---
schema: 1
depot: Hekili/hekili
source_readme_sha: 96ff877c6c69ff71
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# Hekili/hekili

> **Addon World of Warcraft** recommandant les prochaines compétences à lancer, abandonné depuis Midnight.

## Le problème
Suivre en combat la meilleure priorité de sorts avec ses temps de recharge et ressources est difficile.

## Ce que ça fait vraiment
Simule plusieurs sorts à l'avance à partir de listes de priorités issues de SimulationCraft et affiche la suite recommandée.
Le projet est terminé depuis le 20 janvier 2026 : la nouvelle API de Blizzard l'empêche de continuer.

## Comment c'est branché
```mermaid
flowchart TD
  TOC["Hekili.toc"] --> CORE["Core.lua"]
  CORE --> STATE["State.lua"]
  STATE --> SCRP["Scripts.lua"]
  PRIO["Priorities/*.simc"] --> SPEC["classes"]
  SPEC --> SCRP
  SCRP --> UIL["UI.lua"]
```

## Essayer
Aucune commande shell : installation par gestionnaire d'addons ou zip dans `Interface/AddOns`, puis `/hekili` en jeu.

## Coût et pièges
Gratuit. Ne fonctionne plus avec la version Retail actuelle.

## Ce que ce n'est pas
Pas un bot : il conseille mais ne lance rien à la place du joueur.
Plus maintenu pour Retail.

## Alternatives
- Aucune citée dans le README comme remplaçante.

## Pour toi
Ignorer : le projet est arrêté et concerne un jeu.

