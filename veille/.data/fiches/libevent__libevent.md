---
schema: 1
depot: libevent/libevent
source_readme_sha: 8f589df3348ca64f
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# libevent/libevent

> **Bibliothèque C** de boucle d'événements et d'entrées-sorties réseau asynchrones, pour développeurs système.

## Le problème
Gérer des milliers de connexions impose de jongler avec epoll, kqueue, poll ou select selon le système.

## Ce que ça fait vraiment
`event.c` choisit un backend et gère événements, signaux et minuteurs.
`bufferevent` fournit des entrées-sorties bufferisées, y compris avec OpenSSL.
Au-dessus : HTTP, DNS, RPC et WebSocket.

## Comment c'est branché
```mermaid
flowchart TD
  EV["event.c"] --> BK["epoll / kqueue / poll"]
  EV --> MH["minheap-internal.h"]
  BE["bufferevent_sock.c"] --> EV
  BE --> BU["buffer.c"]
  HT["http.c"] --> BE
  DN["evdns.c"] --> EV
  WS["ws.c"] --> HT
```

## Essayer
```bash
mkdir build && cd build
cmake ..
make
make verify
```

## Coût et pièges
Gratuit. CMake ou Autoconf (déprécié depuis 2.2) ; `sudo` pour installer.

## Ce que ce n'est pas
Pas un serveur ni un framework applicatif, et sans intérêt direct hors C/C++.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer, car tu la rencontreras comme dépendance système sans avoir à la programmer.

