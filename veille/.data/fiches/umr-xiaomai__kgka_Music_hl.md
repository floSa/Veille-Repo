---
schema: 1
depot: umr-xiaomai/kgka_Music_hl
source_readme_sha: 326209d491fb4306
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique, dépend d'un SaaS]
verdict: ignorer
---

# umr-xiaomai/kgka_Music_hl

> **Client musical Flutter** non officiel pour écouter Kugou et NetEase sur plusieurs plateformes.

## Le problème
Les services musicaux officiels n'offrent pas la même interface partout.
Retrouver paroles, playlists et cache dans un seul client demande un outil tiers.

## Ce que ça fait vraiment
Il cherche, lit et télécharge des morceaux via des API tierces, en trois qualités.
Il affiche des paroles synchronisées, y compris pour les fichiers locaux, avec recherche en ligne si besoin.
Il importe des playlists QQ Music et NetEase et garde un cache de lecture de 300 Mo.

## Comment c'est branché
```mermaid
flowchart TD
  PG["lib/ui/pages/player_page.dart"] --> PC["player_controller.dart"]
  PC --> AH["music_audio_handler.dart"]
  PC --> MA["music_api.dart"]
  MA --> API["lib/core/api_client.dart"]
  MA --> CS["cache_service.dart"]
  API --> CFG["lib/config/app_config.dart"]
  PC --> KT["LyricsOverlayService.kt"]
```

## Essayer
```bash
flutter pub get
flutter run
flutter test test/local_lyrics_test.dart
```

## Coût et pièges
Flutter 3.11.5 ou plus. L'API par défaut est un serveur tiers, remplaçable par `KA_MUSIC_API_BASE_URL`.
Le README réserve le projet à l'étude et interdit l'usage commercial, sans licence formelle.

## Ce que ce n'est pas
Ce n'est pas un service musical : il dépend d'API non officielles qui peuvent cesser de répondre.
Le droit de lire et télécharger ces contenus n'est pas établi.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : application grand public, sans licence, et dépendante d'API tierces dont rien ne garantit la légalité.

