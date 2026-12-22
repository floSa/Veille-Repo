---
schema: 1
depot: chriskohlhoff/asio
source_readme_sha: 12495ce0ada1e0c2
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier, matière insuffisante]
verdict: ignorer
---

# chriskohlhoff/asio

> **Bibliothèque C++** d'entrées-sorties asynchrones et réseau, pour développeurs système.

## Le problème
Gérer soi-même sockets, minuteries et fils d'exécution en C++ sur plusieurs systèmes est long et fragile.

## Ce que ça fait vraiment
L'application lance des opérations asynchrones sur sockets, résolveurs, minuteries ou fichiers ; un contexte d'exécution les planifie et appelle les gestionnaires. Coroutines, canaux et flux TLS sont présents. Version 1.38.2 annoncée.

## Comment c'est branché
Schéma simplifié à partir du diagramme fourni.
```mermaid
flowchart TD
  APP["Application C++"] --> IO["sockets et timers"]
  IO --> CTX["execution_context"]
  CTX --> SCH["scheduler"]
  SCH --> REA["reactor"]
  REA --> OS["Système"]
  SSL["ssl stream"] --> IO
```

## Essayer
Aucune commande documentée dans le README, qui renvoie à think-async.com et à la documentation jointe.

## Coût et pièges
Gratuit. Compilateur C++ requis, OpenSSL pour TLS. Licence à lire dans le dépôt.

## Ce que ce n'est pas
Ce n'est pas un serveur web ni un framework HTTP. Le README n'est qu'une notice de version.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Brique C++ de bas niveau, sans usage direct pour un travail data ou IA en Python.

