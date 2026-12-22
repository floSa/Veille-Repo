---
schema: 1
depot: Cyletix/CyIME
source_readme_sha: 90a258492ea7a2b3
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: surveiller
---

# Cyletix/CyIME

> **Clavier Android open source basé sur Rime, avec voix, écriture manuscrite et OCR hors ligne.**

## Le problème
Les claviers chinois courants envoient la saisie en ligne et couvrent mal la saisie multimodale.

## Ce que ça fait vraiment
Saisie chinoise (pinyin, doubles pinyin, Wubi) et dix autres langues.
Reconnaissance vocale SenseVoice, écriture manuscrite, LaTeX et OCR sur le téléphone.
Sous-titres en temps réel avec séparation des locuteurs.
Des modèles de phrase entraînés par l'auteur et des plugins Lua.

## Comment c'est branché
```mermaid
flowchart TD
  DATA["app/data/"] --> SRC["app/src/"]
  CORE["plugin-core/"] --> SRC
  PLG["plugins/"] --> CORE
  STORE["store/"] --> SRC
  PAT["patches/"] --> BL["app/build-logic/"]
  BL --> SRC
```

## Essayer
```bash
git clone --recursive https://github.com/Cyletix/CyIME.git
./gradlew assembleDebug
```

## Coût et pièges
Android 9 minimum, ARM64 ; compiler demande JDK 17 et le NDK.
Le modèle de formules manuscrites est entraîné sur des données non commerciales ; vérifier la signature des APK, des forks circulent.

## Ce que ce n'est pas
Pas un clavier pour le seul français et sans version Linux officielle. La version Windows n'est pas publique.

## Alternatives
- Xime : la base GPL-3.0 dont CyIME est un fork.

## Pour toi
À surveiller comme exemple d'inférence embarquée (ONNX, sherpa-onnx) sur mobile, pas comme outil quotidien.

