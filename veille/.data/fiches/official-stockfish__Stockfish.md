---
schema: 1
depot: official-stockfish/Stockfish
source_readme_sha: ae3ef5c2282400d6
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# official-stockfish/Stockfish

> **Moteur d'échecs UCI** libre qui analyse des positions, pour joueurs et développeurs.

## Le problème
Analyser des parties avec précision demande un moteur puissant et ouvert.

## Ce que ça fait vraiment
Reçoit positions et commandes par le protocole UCI et renvoie analyse et meilleur coup.
Recherche en multi-thread avec table de transposition et tables de finales Syzygy optionnelles.
Évalue les positions par un réseau de neurones NNUE.

## Comment c'est branché
```mermaid
flowchart TD
  CL["Client UCI"] --> UCI["uci.cpp"]
  UCI --> ENG["engine.cpp"]
  ENG --> TH["thread.cpp"]
  TH --> SR["search.cpp"]
  SR --> MG["movegen.cpp"]
  SR --> EV["evaluate.cpp"]
  EV --> NN["nnue/network.cpp"]
```

## Essayer
```bash
cd src
make -j profile-build
```

## Coût et pièges
Gratuit, GPL v3 : toute redistribution doit fournir les sources. Le réseau `.nnue` est intégré aux binaires distribués.

## Ce que ce n'est pas
Pas d'interface graphique : il en faut une séparée.
Pas une bibliothèque à intégrer sans conséquence de licence.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer hors intérêt pour les échecs, mais NNUE reste un bel exemple d'inférence sur CPU à étudier.

