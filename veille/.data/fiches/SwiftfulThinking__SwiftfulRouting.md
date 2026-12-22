---
schema: 1
depot: SwiftfulThinking/SwiftfulRouting
source_readme_sha: fda2ee681cdc74e7
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# SwiftfulThinking/SwiftfulRouting

> **Bibliothèque** de navigation programmatique pour applications SwiftUI, destinée aux développeurs iOS.

## Le problème
La navigation SwiftUI est déclarative : décider à l'exécution de la destination oblige à tout déclarer d'avance.

## Ce que ça fait vraiment
`RouterView` remplace `NavigationStack` et chaque vue reçoit un routeur.
Il affiche écrans, alertes, modales multiples, transitions et modules, avec files d'attente.
Une journalisation permet le suivi d'événements.

## Comment c'est branché
```mermaid
flowchart TD
  RV["RouterView.swift"] --> RVI["RouterViewInternal.swift"]
  RVI --> RVM["RouterViewModel.swift"]
  RVI --> AR["AnyRouter.swift"]
  AR --> RP["RouterProtocol.swift"]
  MR["MockRouter.swift"] --> RP
  RVM --> SCR["Screens"]
```

## Essayer
Aucune commande : ajouter dans Xcode le paquet `https://github.com/SwiftfulThinking/SwiftfulRouting.git`, puis `import SwiftfulRouting`.

## Coût et pièges
Gratuit. iOS 17 ou plus pour la version 6, iOS 14 pour la 5.3.6. Le retour par balayage demande une extension à ajouter soi-même.

## Ce que ce n'est pas
Pas un gestionnaire d'état ni une architecture complète.
Il repose sur UIKit sous le capot.

## Alternatives
Non documenté dans le README.

## Pour toi
À ignorer sauf si tu écris une application iOS : aucune utilité pour les modèles ou les données.

