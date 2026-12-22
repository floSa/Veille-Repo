---
schema: 1
depot: macadmins/nudge
source_readme_sha: 9796f05b2225794e
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [matière insuffisante]
verdict: ignorer
---

# macadmins/nudge

> **Une application macOS qui pousse les utilisateurs à mettre leur système à jour.**

## Le problème
Dans un parc de Mac, les mises à jour sont repoussées indéfiniment.
Les administrateurs ont besoin de relances avec des reports contrôlés.

## Ce que ça fait vraiment
Application SwiftUI avec un mode standard et un mode simple, localisée.
Lit ses préférences depuis des profils ou du JSON.
Croise version d'OS et mises à jour disponibles pour choisir quoi afficher.

## Comment c'est branché
```mermaid
flowchart TD
  C["Preferences/PreferencesStructure.swift"] --> P["Preferences.swift"]
  P --> L["UILogic.swift"]
  O["OSVersion.swift"] --> L
  S["SoftwareUpdate.swift"] --> L
  L --> U2["StandardMode.swift"]
  L --> U3["SimpleMode.swift"]
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Gratuit, réservé à macOS. Le README ne montre que des captures d'écran : installation et configuration à chercher ailleurs.

## Ce que ce n'est pas
Ce n'est pas un outil de gestion de parc (MDM) : il affiche des relances.
Il ne concerne ni Windows ni Linux.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf si tu administres des Mac, car le sujet est l'IT interne et non la data.

