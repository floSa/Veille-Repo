---
schema: 1
depot: ninenines/cowboy
source_readme_sha: 50fbb2897bd08134
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# ninenines/cowboy

> Serveur HTTP Erlang/OTP compact et rapide, avec routage, REST et WebSocket, pour développeurs Erlang.

## Le problème
Servir HTTP depuis une application Erlang demande une pile complète, légère et faible en mémoire.

## Ce que ça fait vraiment
D'après le code, des écouteurs clairs ou TLS parlent HTTP/1.1, HTTP/2 ou HTTP/3. Chaque requête traverse la chaîne de streams et le routeur, puis atteint un handler simple, REST ou WebSocket. Il s'appuie sur Ranch pour les connexions.

## Comment c'est branché
```mermaid
flowchart TD
  A["cowboy.erl"] --> B["cowboy_clear / cowboy_tls"]
  B --> C["cowboy_http / http2 / http3"]
  C --> D["cowboy_stream"]
  D --> E["cowboy_router"]
  E --> F["cowboy_handler"]
  F --> G["cowboy_rest / cowboy_websocket"]
```

## Essayer
```bash
make docs
make install-docs
```

## Coût et pièges
Gratuit. Il faut Erlang/OTP (absent de la liste des prérequis) et make. Le README ne décrit pas de commande de démarrage : tout passe par le guide en ligne.

## Ce que ce n'est pas
Pas un framework web complet : un serveur HTTP à embarquer dans une application Erlang. Le README ne documente pas de ligne de commande.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : sans projet Erlang, il n'a aucun usage en data, IA ou MLOps.

