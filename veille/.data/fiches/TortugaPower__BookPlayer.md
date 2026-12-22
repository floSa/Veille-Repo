---
schema: 1
depot: TortugaPower/BookPlayer
source_readme_sha: 1a86ad829acf1fc8
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# TortugaPower/BookPlayer

> **Lecteur de livres audio** pour iPhone et Apple Watch, destiné aux auditeurs ayant leurs fichiers.

## Le problème
Les fichiers audio importés sur iOS se gèrent mal : pas de reprise, ni chapitres, ni suivi de progression.

## Ce que ça fait vraiment
Importe par AirDrop, Fichiers, partage iTunes, AudiobookShelf ou Jellyfin.
Organise en dossiers et playlists, gère chapitres, vitesse, minuterie de sommeil et rembobinage intelligent.
La version Pro ajoute la synchronisation cloud et l'écoute autonome sur Apple Watch.

## Comment c'est branché
```mermaid
flowchart TD
  BP["BookPlayer app iPhone"] --> PLY["Shared/Player AVPlayerEngine"]
  WATCH["BookPlayerWatch"] --> PLY
  BP --> CD["Shared/CoreData"]
  WID["BookPlayerWidgets"] --> CD
  BP --> SVC["Shared/Services"]
  SHARE["BookPlayerShareExtension"] --> SVC
  SVC --> INT["Shared/Integrations"]
```

## Essayer
Aucune commande d'installation ou de compilation n'est documentée dans le README.

## Coût et pièges
Application gratuite, fonctions Pro par achat intégré (RevenueCat). Sentry est utilisé pour les rapports de plantage.

## Ce que ce n'est pas
Pas une boutique de livres audio : vous apportez vos fichiers.
La synchronisation cloud n'est pas dans l'offre gratuite.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer côté data et IA : c'est une application iOS grand public, sans lien avec le traitement de données ou le déploiement de modèles.

