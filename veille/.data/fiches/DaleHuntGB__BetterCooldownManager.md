---
schema: 1
depot: DaleHuntGB/BetterCooldownManager
source_readme_sha: 3eee1fde6ed0a378
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: ignorer
---

# DaleHuntGB/BetterCooldownManager

> **Addon World of Warcraft** qui personnalise le gestionnaire de recharges, pour les joueurs.

## Le problème
L'affichage natif des temps de recharge se personnalise peu.

## Ce que ça fait vraiment
Habille les bordures et le texte des recharges.
Ajoute barres de ressources, d'incantation, de sorts, d'objets et de bijoux.
Importe et exporte des profils, et offre une API à d'autres addons.

## Comment c'est branché
```mermaid
flowchart TD
  TOC["BetterCooldownManager.toc"] --> INIT["Core/Init.xml"]
  INIT --> EVT["Core/EventManager.lua"]
  EVT --> MODS["Modules"]
  EVT --> VIEW["CustomViewers"]
  GUI["Core/GUI.lua"] --> ACE["Libraries/Ace3"]
  GUI --> DEFL["LibDeflate"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
World of Warcraft requis. Développement ralenti : issues fermées et PR rarement examinées.

## Ce que ce n'est pas
Ce n'est pas un outil autonome.
L'habillage des barres de buffs n'est pas encore livré.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : addon de jeu, sans usage data ou IA.

