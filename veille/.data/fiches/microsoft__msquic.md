---
schema: 1
depot: microsoft/msquic
source_readme_sha: 025ed7ca6c8c7b3c
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# microsoft/msquic

> **Implémentation C de QUIC** par Microsoft, multiplateforme, pour clients et serveurs.

## Le problème
TCP avec TLS souffre du blocage entre flux, d'une connexion lente et des changements d'adresse.

## Ce que ça fait vraiment
Flux parallèles fiables ou non, 0-RTT, TLS 1.3, migration de connexion, IO asynchrone et contournement du noyau par XDP. API C, enveloppes C++, couches Rust et C#.

## Comment c'est branché
```mermaid
flowchart TD
  CM["CMakeLists.txt"] --> C["src/core"]
  C --> P["src/platform"]
  C --> G["src/generated"]
  C --> T["src/tools"]
  PL["src/plugins"] --> G
  A["docs/API.md"] --> C
```

## Essayer
Aucune commande documentée dans le README : voir les documents de build et le guide de démarrage.

## Coût et pièges
Compilation CMake ; les plateformes et versions prises en charge sont décrites dans la documentation.

## Ce que ce n'est pas
Pas un serveur HTTP/3 clé en main : c'est la couche de transport.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : brique réseau bas niveau, hors sujet sauf protocole de transfert sur mesure.

