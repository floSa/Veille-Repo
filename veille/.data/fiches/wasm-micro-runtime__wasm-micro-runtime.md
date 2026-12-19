---
schema: 1
depot: wasm-micro-runtime/wasm-micro-runtime
source_readme_sha: 135f645dd89cba6f
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# wasm-micro-runtime/wasm-micro-runtime

> Runtime WebAssembly léger et configurable, pour systèmes embarqués, edge et environnements sécurisés.

## Le problème
Exécuter du WebAssembly sur des appareils à faibles ressources demande un runtime de très petite empreinte.

## Ce que ça fait vraiment
WAMR fournit un cœur (VMcore) qui exécute des modules Wasm en interpréteur, en AoT ou en JIT, le binaire `iwasm` avec WASI et le compilateur AoT `wamrc`. Il propose des liaisons Go, Python et Rust, un support SGX, du multi-thread et des sockets. Le cœur compte quelques dizaines de Ko d'après le README.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  A["Module Wasm"] --> B["wamrc (compilateur AoT)"]
  B --> C["Fichier AoT"]
  A --> D["VMcore"]
  C --> D
  D --> E["iwasm (WASI, CLI)"]
```

## Essayer
```bash
# Aucune commande dans le README : les guides « Build VM core » et
# « Build iwasm » sont des pages de documentation liées.
```

## Coût et pièges
Gratuit. La compilation passe par CMake et dépend de la plateforme visée. Le dépôt a changé d'organisation GitHub, et le domaine wamr.dev n'a pas encore été transféré.

## Ce que ce n'est pas
Pas un navigateur ni un runtime orienté serveur : il cible l'embarqué. Les ports vers d'autres langages sont des dépôts séparés.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Surveiller : utile seulement pour de l'inférence ou des plugins embarqués en edge ; sans cela, hors de ton périmètre.

