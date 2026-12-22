---
schema: 1
depot: damontecres/Wholphin
source_readme_sha: aafb2a9755beb674
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# damontecres/Wholphin

> **Client Android TV pour Jellyfin, avec une interface inspirée de Plex.**

## Le problème
Les utilisateurs venant de Plex ne retrouvent pas leurs repères dans le client Jellyfin officiel.

## Ce que ça fait vraiment
Interface réécrite de zéro, accueil personnalisable et navigation par tiroir.
Lecture par ExoPlayer ou MPV, avec réglages de sous-titres, télé en direct et musique.
Intégration Seerr pour découvrir des films, selon la source d'installation.

## Comment c'est branché
```mermaid
flowchart TD
  ACT["MainActivity.kt"] --> MAIN["MainContent.kt"]
  MAIN --> HOME["HomePage.kt"]
  HOME --> DET["MovieDetails.kt"]
  DET --> PLAY["PlayerFactory.kt"]
  HOME --> DATA["HomeDataService.kt"]
  DATA --> JF["Serveur Jellyfin"]
```

## Essayer
Aucune commande documentée. Installation par Google Play, Amazon Appstore ou APK des releases.

## Coût et pièges
Demande Android 6 ou Fire TV OS 6 et un serveur Jellyfin 10.10 ou 10.11.
Certaines fonctions exigent des plugins côté serveur.

## Ce que ce n'est pas
Pas un fork du client officiel ni un serveur multimédia : sans Jellyfin, l'application ne sert à rien.

## Alternatives
- Client officiel Jellyfin : la voie standard si l'interface Plex ne t'attire pas.

## Pour toi
À ignorer côté travail, car c'est un confort de salon pour qui héberge déjà Jellyfin.

