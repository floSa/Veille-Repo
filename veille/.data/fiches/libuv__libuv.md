---
schema: 1
depot: libuv/libuv
source_readme_sha: c21a178b9518fea8
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# libuv/libuv

> **Bibliothèque C** d'entrées-sorties asynchrones multiplateforme, socle de Node.js, pour développeurs système.

## Le problème
epoll, kqueue et IOCP ont des API différentes.
Écrire du code asynchrone portable à la main est fragile.

## Ce que ça fait vraiment
Fournit une boucle d'événements avec sockets TCP et UDP, DNS et fichiers asynchrones.
Ajoute processus fils, signaux, IPC, TTY, pool de threads et synchronisation.
Conserve une ABI stable au sein d'une version majeure. Utilisée par uvloop et Julia.

## Comment c'est branché
```mermaid
flowchart TD
  A["Application"] --> API["include/uv.h"]
  API --> C["uv-common.c"]
  C --> U["unix/loop.c"]
  C --> W["win/core.c"]
  U --> K["Noyau"]
  W --> K
```

## Essayer
```bash
cmake -B build -DBUILD_TESTING=ON
cmake --build build
(cd build && ctest -C Debug --output-on-failure)
```

## Coût et pièges
Gratuit, mais compilation C ; CMake seul sous Windows.
Le drapeau `-fno-strict-aliasing` est recommandé.

## Ce que ce n'est pas
Pas un serveur HTTP ni un runtime.
L'API en C demande de gérer la mémoire des handles.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : brique sous uvloop que tu peux rencontrer en Python, pas un outil à manipuler directement.

