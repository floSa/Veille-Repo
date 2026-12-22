---
schema: 1
depot: cloudwu/skynet
source_readme_sha: ea65ea7dc2a11d1a
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: ignorer
---

# cloudwu/skynet

> **Framework d'acteurs** en C et Lua, très employé pour les serveurs de jeux.

## Le problème
Écrire un serveur concurrent avec de nombreux utilisateurs est complexe.

## Ce que ça fait vraiment
Un noyau C route les messages entre services, gère sockets et minuteries.
Chaque service est un état Lua isolé ; des services de démarrage, de lancement et de passerelle sont fournis.
Mode cluster disponible.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["skynet_main.c"] --> SRV["skynet_server.c"]
  SRV --> MQ["skynet_mq.c"]
  SRV --> SK["socket_server.c"]
  SRV --> SL["service_snlua.c"]
  SL --> LS["lualib/skynet.lua"]
  SL --> BS["bootstrap.lua"]
```

## Essayer
```bash
git clone https://github.com/cloudwu/skynet.git
cd skynet
make linux
./skynet examples/config
./3rd/lua/lua examples/client.lua
```

## Coût et pièges
Compilation C avec autoconf ; Lua 5.5.0 modifié. FAQ du wiki en chinois.

## Ce que ce n'est pas
Pas un moteur de jeu.
Pas un outil de calcul distribué pour la data.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : serveur de jeux en Lua, hors périmètre.

