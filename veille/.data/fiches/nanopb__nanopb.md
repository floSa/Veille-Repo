---
schema: 1
depot: nanopb/nanopb
source_readme_sha: fa079984262efd4d
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: pip
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# nanopb/nanopb

> **Protocol Buffers en ANSI C** à faible empreinte, pour microcontrôleurs et systèmes contraints en mémoire.

## Le problème
Les implémentations classiques de Protobuf sont trop lourdes pour un microcontrôleur.

## Ce que ça fait vraiment
Un générateur Python transforme les `.proto` en `.pb.c` et `.pb.h`, compilés avec trois fichiers C (encodage, décodage, commun). Options via des fichiers `.options`. Intégrations Make, CMake, Bazel, Meson, PlatformIO, Zephyr.

## Comment c'est branché
```mermaid
flowchart TD
  proto[".proto"] --> gen["generator/nanopb_generator.py"]
  gen --> out[".pb.c et .pb.h"]
  out --> enc["pb_encode.c"]
  out --> dec["pb_decode.c"]
  enc --> com["pb_common.c"]
  dec --> com
```

## Essayer
```bash
pip install --upgrade protobuf grpcio-tools
python generator/nanopb_generator.py myprotocol.proto
cd tests
scons
```

## Coût et pièges
Gratuit, licence Zlib. Un checkout des sources exige Python et `protoc` ; les paquets binaires les incluent.

## Ce que ce n'est pas
Pas une implémentation gRPC, ni destinée aux serveurs où la bibliothèque officielle convient mieux, d'après sa cible annoncée.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller si tu remontes des données de capteurs vers un modèle : format compact compatible avec ton côté Python.

