---
schema: 1
depot: enderneko/Cell
source_readme_sha: f6005b72b09b402c
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier]
verdict: ignorer
---

# enderneko/Cell

> **Addon de cadres de raid pour World of Warcraft, surtout utile aux soigneurs.**

## Le problème
Les cadres de groupe d'origine offrent peu de réglages.
Les soigneurs doivent voir vite les affaiblissements.

## Ce que ça fait vraiment
Dispositions selon la spécialisation, apparence réglable, clic-sorts au clavier et à la souris.
Indicateurs intégrés ou personnalisés, priorités d'affaiblissements et outils de raid.
Des extraits de code étendent le comportement.

## Comment c'est branché
```mermaid
flowchart TD
  CORE["Core.lua"] --> MF["RaidFrames/MainFrame.lua"]
  MF --> RF["Groups/RaidFrame.lua"]
  RF --> UB["UnitButton.lua"]
  UB --> IND["Indicators/Base.lua"]
  UB --> DEB["RaidDebuffs"]
  OPT["Modules/OptionsFrame.lua"] --> CORE
```

## Essayer
Aucune commande shell documentée ; en jeu, `/cell` affiche l'aide.

## Coût et pièges
Gratuit. Le README conseille de désactiver les extraits de code en cas de problème.

## Ce que ce n'est pas
Ce n'est pas un outil hors du jeu.
Certaines demandes de fonctions sont refusées par choix de conception.

## Alternatives
Aucun dépôt nommé ; CompactRaid, Grid2, Aptechka et VuhDo sont cités comme inspirations.

## Pour toi
À ignorer : addon de jeu, sans usage professionnel.

