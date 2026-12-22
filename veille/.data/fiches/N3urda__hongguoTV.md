---
schema: 1
depot: N3urda/hongguoTV
source_readme_sha: 1aedf864d050e110
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer, service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique, dépend d'un SaaS]
verdict: ignorer
---

# N3urda/hongguoTV

> **Client Android TV** non officiel pour les mini-séries Hongguo, en chinois.

## Le problème
Regarder ces mini-séries sur un téléviseur avec une télécommande demande une interface adaptée.

## Ce que ça fait vraiment
Recherche, classements, connexion par QR code, favoris et historique du compte.
Lecteur avec vitesse, qualité, rotation, commentaires et bullet comments.
Mise à jour intégrée qui vérifie version, empreinte et signature.

## Comment c'est branché
```mermaid
flowchart TD
  M["MainActivity.kt"] --> H["HomeFeedScreen.kt"]
  H --> C["ContentRepository.kt"]
  C --> S["Signer.kt"]
  P["PlaybackSources.kt"] --> R["PlaybackRoutes.kt"]
  P --> F["FfmpegAudioDecoder.java"]
  F --> J["ffmpeg_jni.cc"]
  M --> U["AppUpdater.kt"]
```

## Essayer
```bash
./kotlin-tv/gradlew -p kotlin-tv :core:test :app:testDebugUnitTest :app:lintDebug :app:assembleDebug
./scripts/build-kotlin.sh
```

## Coût et pièges
Gratuit. L'interface d'un tiers peut changer ou bloquer à tout moment, et le compte peut être restreint. Android 5.0 minimum, sans validation sur tous les téléviseurs.

## Ce que ce n'est pas
Pas un client officiel ni affilié. La licence GPL couvre le code, pas les contenus. Les anciens dossiers `android/`, `ios/`, `src/` et `server/` ne servent pas à l'APK.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer : application de divertissement liée à un service non officiel, avec un risque juridique et aucun usage data.

