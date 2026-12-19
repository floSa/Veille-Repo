---
schema: 1
depot: Starmel/OpenSuperWhisper
source_readme_sha: b3bcd263bf8b01b4
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# Starmel/OpenSuperWhisper

> Application macOS de dictée et transcription locale avec Whisper, pour qui veut parler plutôt que taper.

## Le problème
Dicter du texte dans n'importe quelle application passe souvent par un service cloud ou par un outil peu configurable.

## Ce que ça fait vraiment
Un raccourci clavier, une touche modificatrice ou un bouton de souris lance l'enregistrement. L'audio passe à un service de transcription qui choisit un moteur Whisper ou Parakeet, puis le texte est collé via le presse-papiers. On peut aussi glisser-déposer des fichiers audio, choisir son micro et télécharger des modèles depuis l'application.

## Comment c'est branché
```mermaid
flowchart TD
  SH["ShortcutManager.swift"] --> RSC["RecordingSessionController.swift"]
  RSC --> AR["AudioRecorder.swift"]
  RSC --> IND["IndicatorWindowManager.swift"]
  AR --> TS["TranscriptionService.swift"]
  TS --> WE["Engines/WhisperEngine.swift"]
  TS --> FA["Engines/FluidAudioEngine.swift"]
  TS --> CB["Utils/ClipboardUtil.swift"]
```

## Essayer
```bash
brew update
brew install opensuperwhisper
```

## Coût et pièges
Gratuit, modèles à télécharger. macOS sur Apple Silicon uniquement (Intel prévu). La compilation locale demande cmake, libomp, rust et ruby, plus `./run.sh build`.

## Ce que ce n'est pas
Pas multiplateforme ni un service de transcription en streaming : le streaming figure encore dans la liste à faire. Un seul mainteneur.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : pratique si tu es sous macOS Apple Silicon et veux de la dictée locale ; sans intérêt pour un pipeline serveur.

