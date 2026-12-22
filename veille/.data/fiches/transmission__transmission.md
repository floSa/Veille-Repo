---
schema: 1
depot: transmission/transmission
source_readme_sha: af5fa8b1d4a7cea0
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# transmission/transmission

> **Client BitTorrent** avec interfaces de bureau, démon serveur et interface web.

## Le problème
Transférer de gros fichiers en pair à pair demande un client stable, y compris sur serveur sans écran.

## Ce que ça fait vraiment
Interfaces macOS, GTK, Qt, démon headless et pilotage web.
`transmission-remote` commande le démon en ligne de commande.
Des outils examinent, créent et modifient des fichiers `.torrent`.

## Comment c'est branché
```mermaid
flowchart TD
  WEB["web/src/main.js"] --> RPC["rpc-server.cc"]
  REM["utils/remote.cc"] --> RPC
  DA["daemon.cc"] --> SES["session.cc"]
  SES --> TOR["torrent.cc"]
  TOR --> ANN["announcer.cc"]
  TOR --> PEER["peer-mgr.cc"]
  TOR --> VER["verify.cc"]
```

## Essayer
```bash
git clone --recurse-submodules https://github.com/transmission/transmission Transmission
cd Transmission
cmake -B build -DCMAKE_BUILD_TYPE=RelWithDebInfo
cd build
cmake --build .
sudo cmake --install .
```

## Coût et pièges
Gratuit. La documentation est annoncée comme périmée et `transmission-cli` est déprécié.

## Ce que ce n'est pas
Pas un moteur de recherche de torrents.
La légalité dépend des contenus échangés.

## Alternatives
Aucun autre projet nommé dans le README.

## Pour toi
Ignorer : sauf pour distribuer de grands jeux de données en torrent, aucun rapport avec ton métier.

