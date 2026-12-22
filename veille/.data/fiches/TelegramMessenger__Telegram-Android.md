---
schema: 1
depot: TelegramMessenger/Telegram-Android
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

# TelegramMessenger/Telegram-Android

> **Code** source officiel du client Telegram pour Android.

## Le problème
Créer un client Telegram ou vérifier son fonctionnement exige le code officiel.

## Ce que ça fait vraiment
Application Java avec code natif et WebRTC pour les appels.
Plusieurs variantes d'APK (boutiques) sont produites depuis le même cœur.
Le protocole MTProto et l'API sont documentés séparément.
Le dépôt inclut des clés factices pour les builds reproductibles.

## Comment c'est branché
```mermaid
flowchart TD
  A["TMessagesProj_App"] --> S["TMessagesProj/src"]
  H["AppHuawei"] --> S
  S --> J["jni"]
  W["webrtc"] --> S
  T["AppTests"] --> S
```

## Essayer
```bash
git clone --recursive --shallow-submodules https://github.com/DrKLO/Telegram.git Telegram
git submodule init && git submodule update --init --recursive --depth=1
```

## Coût et pièges
Obtenir ton `api_id`, une clé de signature et un projet Firebase. Android Studio, NDK et SDK précis.

## Ce que ce n'est pas
Pas le serveur Telegram.
Interdiction d'utiliser le nom et le logo ; publier ton code pour respecter la licence.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Utile seulement pour un client Android dérivé ; pour un bot data, l'API est la bonne porte.

