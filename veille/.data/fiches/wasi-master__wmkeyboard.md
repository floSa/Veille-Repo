---
schema: 1
depot: wasi-master/wmkeyboard
source_readme_sha: 2da8137e0f1123eb
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# wasi-master/wmkeyboard

> **Clavier Android multilingue** hors ligne, avec saisie glissée et boîte à 89 outils.

## Le problème
Un clavier voit tout ce qu'on écrit, et les plus répandus envoient des données à des serveurs. Les alternatives libres manquent de fonctions.

## Ce que ça fait vraiment
Écrit en Kotlin et Jetpack Compose, avec moteurs de texte en Rust. Prédiction et correction locales, translittération (bengali Avro, pinyin), OCR, dictée Whisper ou Parakeet, LLM embarqué LiteRT-LM ou GGUF, plugins Lua en bac à sable.

## Comment c'est branché
```mermaid
flowchart TD
  APP["app"] --> IME["feature/ime"]
  APP --> FT["feature/tools"]
  IME --> LANG["core/language"]
  IME --> SET["core/settings"]
  FT --> CONT["core/content"]
  LANG --> ENG["native/wm-engine"]
  TOOLS["tools/ hors ligne"] --> LANG
```

## Essayer
```bash
./gradlew assembleIntlDebug
./gradlew unitTests
```

## Coût et pièges
Gratuit ; les IA distantes utilisent votre propre clé. La version standard embarque ML Kit, qui envoie ses diagnostics à Google ; prendre F-Droid ou la version hors ligne pour l'éviter. Android 7 minimum.

## Ce que ce n'est pas
Ce n'est pas entièrement sans réseau : météo, traduction en ligne, GIF et recherche y accèdent quand on les utilise. Projet d'août 2026, écrit par une personne avec assistance d'IA.

## Alternatives
Aucune nommée ; le README évoque seulement FlorisBoard, HeliBoard et FUTO pour l'import de dispositions.

## Pour toi
À surveiller : bel exemple de modèles embarqués (ASR, LLM, OCR) sur mobile, utile à étudier, mais très jeune et porté par un seul auteur.

