---
schema: 1
depot: zeromq/libzmq
source_readme_sha: 83bc9eef76bbdac7
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: surveiller
---

# zeromq/libzmq

> **Noyau de messagerie asynchrone** qui étend les sockets, sans courtier central.

## Le problème
Les sockets bruts obligent à réécrire files d'attente, reconnexion et motifs de diffusion.

## Ce que ça fait vraiment
Offre des files de messages asynchrones avec plusieurs motifs et le filtrage par abonnement.
Prend en charge plusieurs transports derrière la même interface.
L'API publique est dans `include/zmq.h`.
Des API DRAFT, instables, existent à côté des stables.

## Comment c'est branché
```mermaid
flowchart TD
  h["include/zmq.h"] --> src["src"]
  ext["external/wepoll, sha1"] --> src
  cmake["CMakeLists.txt"] --> src
  tests["tests"] --> h
  unit["unittests"] --> src
  perf["perf"] --> h
```

## Essayer
```bash
apt-get install libzmq3-dev
brew install zeromq
./vcpkg install zeromq
```

## Coût et pièges
Gratuit, MPL-2.0. La commande apt de l'exemple du README cible Debian 9, ancienne.
Éviter les paquets avec API DRAFT en production.

## Ce que ce n'est pas
Pas un courtier : aucune persistance ni reprise de messages après arrêt.
Pas une file de tâches clé en main.

## Alternatives
Aucune citée dans le README.

## Pour toi
Utile à connaître : brique de communication entre processus, pertinente pour distribuer des calculs ; pour de la persistance, prendre un courtier.

