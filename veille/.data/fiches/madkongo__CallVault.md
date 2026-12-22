---
schema: 1
depot: madkongo/CallVault
source_readme_sha: 49f742821e1cbaa9
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [beaucoup de RAM]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: surveiller
---

# madkongo/CallVault

> **Appli Android qui enregistre, transcrit et résume les appels sur le téléphone.**

## Le problème
Android bloque l'enregistrement des appels et les services de transcription envoient l'audio ailleurs.

## Ce que ça fait vraiment
Enregistre appels classiques et d'applications avec un privilège shell, par ADB embarqué ou Shizuku.
Transcrit avec whisper.cpp et résume avec llama.cpp et Gemma, sur le processeur.
Attribue les locuteurs d'après les deux canaux ; exporte en texte, SRT ou JSON.

## Comment c'est branché
```mermaid
flowchart TD
  SG["settings.gradle.kts"] --> BG["app/build.gradle.kts"]
  GR["libs.versions.toml"] --> BG
  BG --> SRC["app/src"]
  SRC --> SCH["app/schemas"]
  TL["tools/release"] --> BG
  DC["tools/device-checks"] --> SRC
```

## Essayer
```bash
git clone --recursive https://github.com/madkongo/CallVault.git
cd CallVault
./gradlew assembleRelease
```

## Coût et pièges
Android 11 et ARM64 ; modèles de 190 Mo à 2,6 Go, et JDK 17 avec NDK pour compiler.
Enregistrer un appel est réglementé ; le Wi-Fi est requis une fois après chaque redémarrage.

## Ce que ce n'est pas
Pas disponible sur Google Play, et la capture des apps n'est vérifiée que sur deux téléphones.
Repose sur des API Android cachées qui peuvent casser.

## Alternatives
- kitsumed/ShizuCallRecorder : le projet d'origine, si tu utilises déjà Shizuku.

## Pour toi
À surveiller : bon exemple concret de transcription et de résumé embarqués, à observer pour l'inférence locale.

