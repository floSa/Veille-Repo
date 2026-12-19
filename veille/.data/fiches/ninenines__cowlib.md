---
schema: 1
depot: ninenines/cowlib
source_readme_sha: e2bb6076a8b2e969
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

# ninenines/cowlib

> Bibliothèque Erlang pour analyser et construire des messages HTTP/1.1, HTTP/2, HTTP/3 et WebSocket.

## Le problème
Les serveurs web Erlang ont besoin de briques bas niveau fiables pour lire et écrire les protocoles web.

## Ce que ça fait vraiment
Fournit des modules d'analyse HTTP/1, des machines d'état HTTP/2 et HTTP/3, la compression HPACK et QPACK, ainsi que en-têtes, cookies, WebSocket et multipart. Elle privilégie l'exhaustivité à la vitesse : aucune valeur n'est ignorée. C'est la brique sous Cowboy.

## Comment c'est branché

```mermaid
flowchart TD
  A["cow_http.erl"] --> B["cow_http_hd.erl"]
  C["cow_http2.erl"] --> D["cow_http2_machine.erl"]
  D --> E["cow_hpack.erl"]
  F["cow_http3.erl"] --> G["cow_qpack.erl"]
  A --> H["cow_ws.erl"]
```

## Essayer
```bash
make docs
make install-docs
```

## Coût et pièges
Gratuit, licence ISC. Demande une chaîne Erlang (non listée dans les prérequis). Soutien par sponsoring d'une seule personne.

## Ce que ce n'est pas
Ce n'est pas un serveur web : c'est un composant. Elle n'est pas optimisée pour la vitesse.

## Alternatives
Aucune alternative nommée.

## Pour toi
Ignorer : brique Erlang de protocoles web, utile seulement si tu développes sur Cowboy ou Erlang.

