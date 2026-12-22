---
schema: 1
depot: tdlib/telegram-bot-api
source_readme_sha: 3bae926527cbf9b9
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [clé d'API, compte à créer]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [dépend d'un SaaS]
verdict: surveiller
---

# tdlib/telegram-bot-api

> **Serveur auto-hébergé de l'API des bots Telegram**, pour les développeurs de bots.

## Le problème
L'API hébergée limite la taille des fichiers et les options de webhook.

## Ce que ça fait vraiment
S'appuie sur TDLib : chaque requête HTTP devient une requête confiée à un client par bot.
En mode `--local` : téléchargements sans limite, envois jusqu'à 2 000 Mo, webhooks en HTTP sur tout port.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["telegram-bot-api.cpp"] --> HS["HttpServer.h"]
  HS --> HC["HttpConnection.cpp"]
  HC --> Q["Query.cpp"]
  Q --> CM["ClientManager.cpp"]
  CM --> CL["Client.cpp"]
  CL --> WH["WebhookActor.cpp"]
```

## Essayer
```sh
git clone --recursive https://github.com/tdlib/telegram-bot-api.git
cd telegram-bot-api
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Release ..
cmake --build . --target install
```

## Coût et pièges
Il faut obtenir ses `api_id` et `api_hash`, compiler avec OpenSSL, zlib et gperf.
HTTP seulement : prévoir un proxy TLS. Appeler `logOut` avant de migrer un bot.

## Ce que ce n'est pas
Pas un framework de bot ni un Telegram indépendant.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Utile si un bot d'alertes ou d'assistant IA doit manipuler de gros fichiers ; sinon l'API hébergée suffit.

