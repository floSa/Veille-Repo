---
schema: 1
depot: GrapheneOS/Messaging
source_readme_sha: 3f7ca8b5509a36f7
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence non déclarée, matière insuffisante]
verdict: ignorer
---

# GrapheneOS/Messaging

> **Application SMS et MMS** de GrapheneOS, pour les utilisateurs de ce système.

## Le problème
Le système a besoin d'une messagerie SMS maintenue.

## Ce que ça fait vraiment
Issue d'AOSP Messaging, en réécriture en Kotlin et Jetpack Compose.
Les contrôles de PR exigent lint, tests et couverture minimale.

## Comment c'est branché
```mermaid
flowchart TD
  A["settings.gradle.kts"] --> B["app/"]
  C["libs.versions.toml"] --> B
  B --> D["src/com/"]
  D --> E["res/layout"]
  D --> F["jni/GifTranscoder.cpp"]
  G["AndroidManifest.xml"] --> D
```

## Essayer
```bash
./gradlew ktlintCheck :app:detektDebug
./gradlew :app:testDebugUnitTest
./gradlew :app:connectedDebugAndroidTest
```

## Coût et pièges
Java et le SDK Android requis ; les tests connectés demandent un appareil. Aucune licence déclarée au catalogue.

## Ce que ce n'est pas
Ce n'est pas une messagerie chiffrée de bout en bout.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, car c'est une application mobile système sans lien avec la data.

