---
schema: 1
depot: DrKLO/Telegram
source_readme_sha: f14f594cba6f95b5
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [compte à créer, service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft, dépend d'un SaaS]
verdict: ignorer
---

# DrKLO/Telegram

> **Code** source du client Telegram Android, même contenu que le dépôt officiel.

## Le problème
Construire un client compatible sans le code de référence est très long.

## Ce que ça fait vraiment
Client de messagerie avec protocole MTProto, appels groupés via WebRTC et portefeuille intégré.
Du code natif C++ gère réseau, médias et moteur de portefeuille.
Le README reprend celui du dépôt TelegramMessenger.

## Comment c'est branché
```mermaid
flowchart TD
  L["LaunchActivity.java"] --> M["MessagesController.java"]
  M --> P["TLRPC.java"]
  G["GroupCallMessagesController"] --> P
  G --> V["VoIPService.java"]
  W["WalletEngineBridge.cpp"] --> E["wallet_engine.cpp"]
```

## Essayer
```bash
git clone --recursive --shallow-submodules https://github.com/DrKLO/Telegram.git Telegram
git submodule init && git submodule update --init --recursive --depth=1
```

## Coût et pièges
`api_id`, clé de signature et Firebase à créer. Android Studio 2025.1.4, NDK et SDK 36.

## Ce que ce n'est pas
Pas le serveur, et pas un client personnalisable sans publier ton code.
Doublon avec TelegramMessenger/Telegram-Android.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Un seul des deux dépôts mérite d'être suivi, et aucun ne sert un projet data.

