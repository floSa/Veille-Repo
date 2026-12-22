---
schema: 1
depot: airbnb/HorizonCalendar
source_readme_sha: ba0ebb0a74aab6c5
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# airbnb/HorizonCalendar

> Composant calendrier déclaratif d'Airbnb, pour développeurs d'applications iOS.

## Le problème
Le calendrier natif se personnalise mal pour des sélections de plages ou des mises en page sur mesure.

## Ce que ça fait vraiment
Il affiche des mois en vertical ou en horizontal, en SwiftUI comme en UIKit.
Jours, en-têtes, plages et fonds acceptent des vues personnalisées.
Il gère de très longues périodes en recyclant les vues.
Il propose accessibilité, écriture de droite à gauche et tous les calendriers de Foundation.

## Comment c'est branché
```mermaid
flowchart TD
  cvc["CalendarViewContent.swift"] --> cv["CalendarView.swift"]
  cvr["CalendarViewRepresentable.swift"] --> cv
  cv --> sc["CalendarScrollView.swift"]
  sc --> vip["VisibleItemsProvider.swift"]
  vip --> fp["FrameProvider.swift"]
  vip --> re["ItemViewReuseManager.swift"]
```

## Essayer
Aucune commande shell documentée : ajouter le paquet par Swift Package Manager, Carthage ou `pod 'HorizonCalendar'`.

## Coût et pièges
Gratuit ; iOS 11, Swift 5 et Xcode 10.2 au minimum.

## Ce que ce n'est pas
Pas une application d'agenda ni une synchronisation d'événements.
Réservé à iOS.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : composant d'interface iOS, hors périmètre data et IA.

