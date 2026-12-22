---
schema: 1
depot: shnulaa/FlutterIPTV
source_readme_sha: 941b5acd3469eb3a
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée]
verdict: ignorer
---

# shnulaa/FlutterIPTV

> **Lecteur IPTV Flutter pour Windows, Android et Android TV, listes fournies par l'utilisateur.**

## Le problème
Lire ses listes M3U sur téléviseur avec une télécommande est peu commode avec un lecteur généraliste.

## Ce que ça fait vraiment
Importe des listes M3U ou TXT par fichier, URL ou QR code, affiche l'EPG XMLTV, gère favoris et historique. Lecture par `media_kit`, ou ExoPlayer sur Android TV. Écran partagé en quatre et réception DLNA.

## Comment c'est branché
```mermaid
flowchart TD
  AND["android/app"] --> MAIN["lib/main.dart"]
  WIN["windows/runner"] --> MAIN
  MPV["windows/cmake/libmpv.cmake"] --> WIN
  MAIN --> FEAT["lib/features"]
  FEAT --> CORE["lib/core"]
  TEST["test/"] --> CORE
```

## Essayer
```bash
git clone https://github.com/shnulaa/FlutterIPTV.git
cd FlutterIPTV
flutter pub get
flutter run -d windows
```

## Coût et pièges
Compiler demande Flutter 3.5+, plus Android Studio ou Visual Studio. Le README annonce MIT, mais le catalogue ne relève aucune licence.

## Ce que ce n'est pas
Aucune chaîne ni liste n'est fournie. La légalité des sources est à ta charge. Interface et documentation surtout en chinois.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, car c'est un lecteur multimédia grand public sans rapport avec la data ou le MLOps.

