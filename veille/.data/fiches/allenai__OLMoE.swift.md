---
schema: 1
depot: allenai/OLMoE.swift
source_readme_sha: b2cb700a3dda1dd7
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [dernier commit ancien]
verdict: surveiller
---

# allenai/OLMoE.swift

> **Application iOS qui exécute le modèle ouvert OLMoE hors ligne sur l'appareil.**

## Le problème
Interroger un modèle de langage passe d'ordinaire par un serveur distant, qui reçoit les données.

## Ce que ça fait vraiment
Télécharge les fichiers du modèle puis génère les réponses localement, même en mode avion. S'appuie sur llama.cpp et ggml. Une fonction Lambda avec attestation de l'appareil sert uniquement le partage de conversations.

## Comment c'est branché
```mermaid
flowchart TD
  VIEW["Views ContentView"] --> MODEL["OLMoE.swift/Model"]
  CONF["Configuration.swift"] --> MODEL
  FLAGS["Constants FeatureFlags"] --> VIEW
  MODEL --> LAMBDA["lambda_function.py"]
  LAMBDA --> ATT["attestation.py"]
```

## Essayer
```bash
git clone https://github.com/allenai/OLMoE.swift.git
```

## Coût et pièges
Xcode, et un appareil du niveau iPhone 15 Pro ou plus. Le téléchargement initial du modèle demande de la place.

## Ce que ce n'est pas
Ce n'est pas un SDK d'inférence générique ni une application Android. Le dépôt n'a pas été poussé depuis avril 2025.

## Alternatives
- LlamaCPP : le moteur sous-jacent, à préférer pour intégrer un autre modèle.

## Pour toi
Surveiller, car c'est un exemple lisible d'inférence embarquée d'un modèle ouvert, utile si tu vises le mobile.

