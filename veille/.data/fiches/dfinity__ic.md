---
schema: 1
depot: dfinity/ic
source_readme_sha: fee2dc3aebd7b4cc
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [beaucoup de RAM]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence à vérifier]
verdict: ignorer
---

# dfinity/ic

> **Code** Rust du réseau blockchain Internet Computer, pour ingénieurs système et cryptographes.

## Le problème
Vérifier ce qu'exécutent les nœuds du réseau exige l'accès au code et des builds reproductibles.

## Ce que ça fait vraiment
Contient la réplique en Rust (cryptographie, registre, gouvernance NNS), les images système des nœuds et un script qui reconstruit et vérifie les versions proposées.

## Comment c'est branché
```mermaid
flowchart TD
  B["MODULE.bazel"] --> CR["rs/crypto"]
  CR --> RG["rs/registry"]
  RG --> N["rs/nns"]
  B --> OS["ic-os components"]
  OS --> G["guestos et hostos"]
  CI["ci/"] --> P["publish/"]
```

## Essayer
```bash
./ci/container/build-ic.sh -b -c
```

## Coût et pièges
x86-64, 16 Go de mémoire, 100 Go de disque, Ubuntu 22.04 et Podman. Certains composants ont des licences plus restrictives qu'Apache 2.0.

## Ce que ce n'est pas
Pas l'outil pour développer des applications : le SDK de canisters est recommandé. Les contributions externes ne sont pas encore ouvertes.

## Alternatives
non documenté

## Pour toi
À ignorer : infrastructure blockchain lourde, sans rapport avec la data ou le MLOps.

