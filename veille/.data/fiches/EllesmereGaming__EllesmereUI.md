---
schema: 1
depot: EllesmereGaming/EllesmereUI
source_readme_sha: dccc057c73429d92
ecrite_le: 2026-12-19
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence à vérifier, matière insuffisante]
verdict: ignorer
---

# EllesmereGaming/EllesmereUI

> Suite d'addons pour World of Warcraft qui regroupe toute l'interface de jeu en vingt modules.

## Le problème
Régler séparément barres d'action, cadres d'unités et gestion des temps de recharge dans WoW est fastidieux.

## Ce que ça fait vraiment
Addon Lua modulaire : un socle commun (couleurs, mode de déplacement, réglages par spécialisation) charge des modules de HUD (barres d'action, cadres d'unités, de raid, gestionnaire de recharges, minicarte). Un module d'options construit les pages de réglages. Il annonce 20 modules et un profil unique. README court : détails non documentés ici.

## Comment c'est branché

```mermaid
flowchart TD
  A["EllesmereUI.lua"] --> B["EUI_UnlockMode.lua"]
  A --> C["EllesmereUIActionBars"]
  A --> D["EllesmereUIUnitFrames"]
  A --> E["EllesmereUICooldownManager"]
  F["EllesmereUIOptions"] --> A
```

## Essayer
Aucune commande documentée : l'installation passe par un site de téléchargement.

## Coût et pièges
Gratuit. Licence présente mais non identifiée : à vérifier. Les tickets GitHub sont fermés au profit de sites externes ; 418 issues restent ouvertes.

## Ce que ce n'est pas
Ce n'est pas un outil hors du jeu. Le suivi des bugs ne se fait plus sur GitHub.

## Alternatives
Aucune alternative nommée.

## Pour toi
Ignorer : interface de jeu WoW, étrangère à ton métier.

