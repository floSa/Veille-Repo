---
schema: 1
depot: openAnimeFlow/AnimeFlow
source_readme_sha: bcb75b100cdc7a5b
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers, compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft, licence à vérifier, dépend d'un SaaS]
verdict: ignorer
---

# openAnimeFlow/AnimeFlow

> **Client Flutter** pour suivre et regarder des animes, avec danmaku et super-résolution.

## Le problème
Trouver, suivre et regarder des séries passe par plusieurs sites.

## Ce que ça fait vraiment
Lit depuis des sources configurables par XPath, affiche des commentaires défilants, applique Anime4K en temps réel.
Synchronise la collection Bangumi et identifie une série par capture via trace.moe.

## Comment c'est branché
```mermaid
flowchart TD
  main["lib/main.dart"] --> app["lib/app"]
  app --> feat["lib/features"]
  feat --> core["lib/core"]
  feat --> vp["packages/video_player"]
  arch["tool/architecture_guard"] --> feat
```

## Essayer
```bash
git clone https://github.com/openAnimeFlow/AnimeFlow.git
cd AnimeFlow
flutter pub get
flutter run -d linux --dart-define-from-file=dart_defines.json
```

## Coût et pièges
Gratuit ; la compilation demande Flutter et un identifiant plus un secret pour l'API AnimeFlow. La super-résolution sollicite le GPU.

## Ce que ce n'est pas
Pas une source de contenu licencié garantie.
Le fichier est AGPL-3.0 mais le README parle de licence privée pour l'étude : contradiction.

## Alternatives
- Aucune citée dans le README.

## Pour toi
Ignorer : loisir, avec une licence contradictoire ; le garde-fou d'architecture est le seul détail à noter.

