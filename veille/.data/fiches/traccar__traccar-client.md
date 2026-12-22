---
schema: 1
depot: traccar/traccar-client
source_readme_sha: 48f79e4d4ecfe3a8
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: surveiller
---

# traccar/traccar-client

> **Application mobile qui envoie la position GPS à ton propre serveur Traccar.**

## Le problème
Les services de suivi hébergent tes positions chez eux.
Il faut un émetteur mobile pour un serveur que tu contrôles.

## Ce que ça fait vraiment
Envoie la position en arrière-plan à intervalles réglables.
Précision et consommation de données configurables.
Réglage possible par QR code ; compatible avec des plateformes GPS tierces.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["lib/main.dart"] --> MS["main_screen.dart"]
  MS --> ST["status_screen.dart"]
  MS --> SET["settings_screen.dart"]
  ST --> GEO["geolocation_service.dart"]
  GEO --> CFG["configuration_service.dart"]
  SET --> PREF["preferences.dart"]
  CFG --> PREF
```

## Essayer
```bash
flutter pub get
flutter run
```

## Coût et pièges
Gratuit, mais il faut un serveur Traccar. Le suivi en arrière-plan dépend des permissions et de la batterie.

## Ce que ce n'est pas
Ce n'est pas le serveur ni la carte.
Seule, l'application ne visualise pas les trajets.

## Alternatives
Aucune citée dans le README.

## Pour toi
À surveiller pour collecter des traces GPS à analyser en gardant la main sur les données.

