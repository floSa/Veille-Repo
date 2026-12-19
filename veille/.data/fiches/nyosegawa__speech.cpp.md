---
schema: 1
depot: nyosegawa/speech.cpp
source_readme_sha: 25e0147ae17344df
ecrite_le: 2026-12-19
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: adopter
---

# nyosegawa/speech.cpp

> Commande et bibliothèque C++ pour synthèse vocale, transcription, détection de voix et diarisation en local.

## Le problème
Faire tourner TTS et ASR en local demande souvent Python, CUDA et un assemblage de modèles disparates.

## Ce que ça fait vraiment
Une commande `speech` et une bibliothèque `libspeech` (API C) sur ggml, CPU, Metal ou Vulkan. Télécharge les modèles par nom depuis Hugging Face : Qwen3-TTS, Qwen3-ASR, Parakeet, Silero VAD, diarisation, amélioration audio, dialogue. `speech serve` imite l'API audio d'OpenAI. Mesures de CER et latence publiées.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.

```mermaid
flowchart LR
    C["speech CLI"] --> L["libspeech"]
    L --> G["ggml CPU Metal Vulkan"]
    H["Hugging Face"] --> M["Modèles GGUF"]
    M --> L
    S["speech serve"] --> L
    O["Client OpenAI"] --> S
```

## Essayer
```sh
curl -fsSL https://raw.githubusercontent.com/nyosegawa/speech.cpp/main/install.sh | sh
speech tts qwen3-tts-0.6b --voice ryan -o hello.wav "Hello. It will be sunny in Tokyo tomorrow."
speech asr qwen3-asr-0.6b hello.wav
speech serve --open
```

## Coût et pièges
Gratuit, mais les modèles pèsent de 0,3 à 80 Go. Licences par modèle (KLab-ASR : non commercial). Le serveur écoute en local sans authentification.

## Ce que ce n'est pas
Pas un service cloud. Les benchmarks portent surtout sur le japonais, ils ne valent pas pour toutes les langues.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À adopter pour la voix locale : un seul binaire, API compatible OpenAI, benchmarks chiffrés.

