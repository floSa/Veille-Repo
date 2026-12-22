---
schema: 1
depot: open-quantum-safe/liboqs
source_readme_sha: 02ae139d8cf1af2c
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: fondation
alertes: [licence à vérifier]
verdict: surveiller
---

# open-quantum-safe/liboqs

> Bibliothèque C d'algorithmes post-quantiques, pour la recherche et le prototypage cryptographique.

## Le problème
Les algorithmes à clé publique actuels seraient menacés par l'ordinateur quantique, et les remplaçants restent à éprouver.

## Ce que ça fait vraiment
Elle réunit des mécanismes d'encapsulation de clés et de signatures derrière une API commune.
Elle couvre notamment ML-KEM, ML-DSA, SLH-DSA, LMS et XMSS.
Elle fournit des tests et des programmes de mesure de performance.

## Comment c'est branché
```mermaid
flowchart TD
  cm["CMakeLists.txt"] --> kem["src/kem/kem.c"]
  kem --> ml["src/kem/ml_kem"]
  cm --> sig["src/sig"]
  sig --> dsa["src/sig/ml_dsa"]
  cm --> stf["src/sig_stfl"]
```

## Essayer
```bash
git clone -b main https://github.com/open-quantum-safe/liboqs.git
cd liboqs
mkdir build && cd build
cmake -GNinja ..
ninja
ninja run_tests
```

## Coût et pièges
Gratuit ; CMake, Ninja et GCC 7.1 au moins. Les algorithmes n'ont pas tous le même niveau de support.

## Ce que ce n'est pas
Pas destinée à la production ni aux données sensibles, selon le README.
Pas un protocole TLS prêt à l'emploi.

## Alternatives
Aucune nommée comme remplaçante dans le README.

## Pour toi
À surveiller si tu dois anticiper la migration post-quantique de tes données ; aucun usage direct en data ou IA aujourd'hui.

