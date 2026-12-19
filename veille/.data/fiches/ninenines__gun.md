---
schema: 1
depot: ninenines/gun
source_readme_sha: b452abec4662e69c
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# ninenines/gun

> Client HTTP/1.1, HTTP/2 et WebSocket pour Erlang, pour les développeurs de services Erlang et Elixir.

## Le problème
Un service Erlang a besoin d'un client HTTP à connexion persistante, supervisé et compatible avec les proxys.

## Ce que ça fait vraiment
`src/gun.erl` gère la connexion sur TCP ou TLS et délègue aux modules `gun_http`, `gun_http2`, `gun_ws` et `gun_socks`. La connexion reste ouverte et se rouvre dès que le serveur la ferme. Tout est supervisé automatiquement. Chaînage de proxys Socks et HTTP.

## Comment c'est branché
```mermaid
flowchart TD
  A["src/gun_app.erl"] --> B["src/gun_sup.erl"]
  B --> C["src/gun_conns_sup.erl"]
  C --> D["src/gun.erl"]
  D --> E["src/gun_tls.erl"]
  D --> F["src/gun_http2.erl"]
  D --> G["src/gun_ws.erl"]
```

## Essayer
```bash
make docs
make install-docs
```

## Coût et pièges
Gratuit. Il faut un environnement Erlang, non listé parmi les prérequis. Le README ne donne pas de commande d'installation dans un projet : voir le guide en ligne.

## Ce que ce n'est pas
Pas un client synchrone « requête puis réponse » : il garde une connexion permanente et fonctionne par messages. Pas pour Python ni pour la data.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : excellente bibliothèque Erlang, mais hors de ton écosystème data / IA / MLOps.

