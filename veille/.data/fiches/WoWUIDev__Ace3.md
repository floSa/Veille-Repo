---
schema: 1
depot: WoWUIDev/Ace3
source_readme_sha: 55bdb0f18034272f
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# WoWUIDev/Ace3

> **Cadre Lua** pour développer des addons World of Warcraft : cycle de vie, sauvegarde, configuration.

## Le problème
Chaque addon réimplémente événements, variables sauvegardées, options et communications.

## Ce que ça fait vraiment
`LibStub` charge des modules versionnés ; `AceAddon` gère le cycle de vie.
`AceEvent`, `AceDB`, `AceComm` et `AceTimer` fournissent les services.
`AceConfig` produit des fenêtres d'options avec `AceGUI`.

## Comment c'est branché
```mermaid
flowchart TD
  LS["LibStub.lua"] --> AA["AceAddon-3.0"]
  AA --> EV["AceEvent-3.0"]
  AA --> DB["AceDB-3.0"]
  AC["AceConfig-3.0"] --> CD["AceConfigDialog-3.0"]
  CD --> GU["AceGUI-3.0"]
  TS["tests/runall.sh"] --> AA
```

## Essayer
Aucune commande documentée. Référencer les bibliothèques voulues dans `.pkgmeta` via le SVN WoWAce.

## Coût et pièges
Gratuit. Le SVN CurseForge reste la source de référence, pas ce dépôt GitHub. Licence à vérifier.

## Ce que ce n'est pas
Ce n'est pas un addon utilisable seul.
Ce n'est pas un cadre hors de World of Warcraft.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : développement d'addons de jeu, sans lien avec la data.

