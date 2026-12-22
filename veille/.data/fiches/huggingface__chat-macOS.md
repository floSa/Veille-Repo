---
schema: 1
depot: huggingface/chat-macOS
source_readme_sha: 0b1c772bfcf65293
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [archivé, dernier commit ancien]
verdict: ignorer
---

# huggingface/chat-macOS

> **Client de chat** natif macOS pour modèles de langage ouverts, signé Hugging Face.

## Le problème
Passer par le navigateur pour interroger un modèle casse le flux de travail au bureau.

## Ce que ça fait vraiment
Application SwiftUI avec conversations et assistants, raccourci global, mise à jour par `appcast.xml` et une extension VSCode qui fournit le code courant comme contexte.

## Comment c'est branché
```mermaid
flowchart TD
  A["HuggingChat_MacApp.swift"] --> B["AppDelegate.swift"]
  A --> C["Views"]
  C --> D["Models"]
  C --> E["Resources"]
  F["appcast.xml"] --> B
  G["Config.xcconfig"] --> A
```

## Essayer
```bash
brew install --cask huggingchat
git clone https://github.com/huggingface/chat-macOS.git
```

## Coût et pièges
macOS 14 et Xcode 16 pour compiler. Dépôt archivé, sans correctifs depuis février 2025. Le besoin d'un compte Hugging Face n'est pas détaillé dans le README.

## Ce que ce n'est pas
Plus un produit maintenu. L'exécution locale de modèles n'est pas documentée dans le README.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : archivé, donc rien à adopter ; utile seulement comme exemple de client SwiftUI.

