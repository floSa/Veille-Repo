---
schema: 1
depot: arvidn/libtorrent
source_readme_sha: 66442144f10eb0ae
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier]
verdict: ignorer
---

# arvidn/libtorrent

> **Bibliothèque C++** du protocole BitTorrent et de ses extensions, pour serveurs et appareils embarqués.

## Le problème
Implémenter BitTorrent et ses extensions correctement est long et semé de cas limites.
Il faut un moteur configurable, du serveur à l'embarqué.

## Ce que ça fait vraiment
Implémente le protocole et les extensions les plus répandues, dont la DHT Kademlia avec signatures ed25519.
Expose une API C++, avec des bindings Python et C.
Couverte par des tests, des fuzzers et un dossier de simulation.

## Comment c'est branché
```mermaid
flowchart TD
  PY["bindings/python"] --> INC["include/libtorrent"]
  EX["examples"] --> INC
  INC --> SRC["src"]
  SRC --> KAD["src/kademlia"]
  SRC --> ED["src/ed25519"]
  TST["test"] --> SRC
```

## Essayer
```bash
b2
```
À lancer à la racine, avec boost et boost-build installés ; les exemples se compilent depuis leur dossier.

## Coût et pièges
Gratuit ; dépend de Boost.
Licence non identifiée par GitHub : la lire avant d'embarquer la bibliothèque.

## Ce que ce n'est pas
Pas un client torrent prêt à l'emploi avec interface.
Le README reste succinct et renvoie à libtorrent.org pour la documentation.

## Alternatives
non documenté dans le README.

## Pour toi
À ignorer sauf besoin de distribuer de gros jeux de données en pair à pair, où les bindings Python seraient le point d'entrée.

