---
schema: 1
depot: jellyfin/jellyfin-androidtv
source_readme_sha: 89745bb6cce4acd6
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# jellyfin/jellyfin-androidtv

> **Client Jellyfin** pour Android TV, Nvidia Shield et Fire TV.

## Le problème
Regarder sa médiathèque auto-hébergée sur un téléviseur demande une interface à la télécommande.

## Ce que ça fait vraiment
Se connecte à un serveur Jellyfin, parcourt et recherche la bibliothèque, lit via Media3/ExoPlayer avec session média et gère les préférences.

## Comment c'est branché
```mermaid
flowchart TD
  A["JellyfinApplication.kt"] --> DI["di Koin"]
  DI --> AU["auth"]
  DI --> PB["playback core"]
  PB --> EX["media3 exoplayer"]
  PB --> J["playback jellyfin"]
  J --> S["serveur Jellyfin"]
  AU --> S
```

## Essayer
```bash
./gradlew assembleDebug
```

## Coût et pièges
Un serveur Jellyfin est nécessaire. La branche `master` est instable : partir d'une branche `release-x.y.z`.

## Ce que ce n'est pas
Pas le serveur multimédia, et pas un client pour téléphone.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : usage de salon, sans lien avec data ou IA.

