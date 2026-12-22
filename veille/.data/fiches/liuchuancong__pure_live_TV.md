---
schema: 1
depot: liuchuancong/pure_live_TV
source_readme_sha: 0c57ed507a687033
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# liuchuancong/pure_live_TV

> **Lecteur Android TV** qui agrège de nombreuses plateformes de direct, pilotable à la télécommande.

## Le problème
Regarder des directs de plusieurs sites sur une télévision oblige à changer d'application.

## Ce que ça fait vraiment
Une trentaine de plateformes et des sources IPTV M3U, avec recherche, favoris, commentaires défilants et plusieurs moteurs de lecture. Un téléphone sert de télécommande par QR code. Sauvegarde et synchronisation sur le réseau local.

## Comment c'est branché
```mermaid
flowchart TD
  MN["lib/main.dart"] --> CO["lib/core"]
  CO --> MD["lib/modules"]
  MD --> SV["lib/services"]
  SV --> PL["lib/platforms"]
  SV --> WB["web_remote/src"]
  MN --> AN["android/app"]
```

## Essayer
```bash
flutter pub get
flutter build apk --release --flavor impeller --split-per-abi \
  --target-platform android-arm,android-arm64,android-x64
```

## Coût et pièges
Android 7.0 ou plus. La haute définition Bilibili demande de se connecter. Le README annonce GPL-3.0 alors que le catalogue indique AGPL-3.0.

## Ce que ce n'est pas
Pas un service de contournement d'abonnement, selon le README. Les contenus restent la propriété des plateformes.

## Alternatives
pure_live, la version mobile dont il dérive ; dart_simple_live, cité comme référence.

## Pour toi
À ignorer : application de divertissement sans lien avec la data ou l'IA.

