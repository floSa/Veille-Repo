---
schema: 1
depot: Baseflow/flutter-geolocator
source_readme_sha: 8a10d8f69b0d8621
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

# Baseflow/flutter-geolocator

> **Plugin Flutter de géolocalisation** pour Android, iOS, macOS, web et Windows.

## Le problème
Obtenir la position demande du code natif différent sur chaque plateforme.

## Ce que ça fait vraiment
Expose une API unique via une architecture fédérée.
Chaque plateforme a son paquet d'implémentation derrière une interface commune, avec du code natif.

## Comment c'est branché
```mermaid
flowchart TD
  F["geolocator.dart"] --> I["platform_interface"]
  I --> A["geolocator_android"]
  I --> P["geolocator_apple"]
  I --> W["geolocator_web"]
  I --> WIN["geolocator_windows"]
  A --> J["GeolocatorPlugin.java"]
```

## Essayer
Aucune commande documentée ; voir le README du paquet `geolocator`.

## Coût et pièges
Il faut un projet Flutter. Les autorisations de localisation sont à gérer par plateforme.

## Ce que ce n'est pas
Ce n'est pas un service de cartographie ni de géocodage, d'après ce README.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer, car c'est une brique mobile Flutter sans lien avec l'analyse de données.

