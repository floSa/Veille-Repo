---
schema: 1
depot: chenxiaolong/BCR
source_readme_sha: f712f707592ffb10
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# chenxiaolong/BCR

> **Enregistreur d'appels Android** minimal, pour appareils rootés ou firmware personnalisé.

## Le problème
Android réserve la capture du flux d'appel aux applications système.

## Ce que ça fait vraiment
Installé comme application système, enregistre automatiquement les appels entrants et sortants.
Formats Opus, AAC, FLAC, WAV ou AMR, avec règles d'enregistrement et métadonnées JSON optionnelles.
Aucune permission réseau.
Livré en module Magisk ou KernelSU.

## Comment c'est branché
```mermaid
flowchart TD
  LIBS["libs.versions.toml"] --> ROOT["build.gradle.kts"]
  ROOT --> GRADLE["app/build.gradle.kts"]
  GRADLE --> SRC["app/src"]
  SRC --> CUST["customize.sh"]
  CUST --> BOOT["boot_common.sh"]
  CUST --> PFS["post-fs-data.sh"]
```

## Essayer
```bash
./gradlew assembleDebug
./gradlew zipDebug
```

## Coût et pièges
Root ou firmware personnalisé, Android 9 ou plus.
Aucune annonce à l'interlocuteur : là où son consentement est exigé, c'est à toi de l'informer.

## Ce que ce n'est pas
Pas compatible avec un téléphone d'origine non rooté.
La stéréo n'est connue pour fonctionner que sur des Pixel récents ; aucune transcription.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : rooter un téléphone et gérer un risque juridique ne vaut pas la peine pour collecter de l'audio.

