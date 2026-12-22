---
schema: 1
depot: WebAssembly/wasi-threads
source_readme_sha: c27e44e0a2838b40
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence non déclarée, dernier commit ancien]
verdict: ignorer
---

# WebAssembly/wasi-threads

> **Proposition WASI héritée pour créer des threads dans WebAssembly, destinée aux moteurs Preview 1.**

## Le problème
La proposition de threads WebAssembly fournit mémoire partagée et atomiques, mais aucun moyen de lancer un thread hors navigateur.

## Ce que ça fait vraiment
Définit une seule fonction, `wasi_thread_spawn`, qui réinstancie le module sur la même mémoire partagée.
Une suite de tests en C et WAT vérifie création et sortie des threads.
Wasmtime, WAMR, Wasmer et toywasm la prennent en charge.

## Comment c'est branché
```mermaid
flowchart TD
  A["README.md"] --> B["wasi-threads.wit.md"]
  B --> C["wasi-threads.abi.md"]
  I["test/build.sh"] --> J["build-c.sh"]
  I --> K["build-wat.sh"]
  K --> G["wasi_threads_spawn.wat"]
  G --> D["manifest.json"]
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Gratuit, mais aucune licence déclarée au catalogue.
Une instance par thread consomme plus de mémoire et gêne `dlopen()`.

## Ce que ce n'est pas
Pas l'avenir des threads WASI : le travail continue dans shared-everything-threads.
Pas une compatibilité POSIX complète (`pthread_cancel` écarté).

## Alternatives
- WebAssembly/shared-everything-threads : la voie visée pour WASI 0.2 et au-delà.
- WebAssembly/wasi-parallel : boucle parallèle de type OpenMP.

## Pour toi
Ignorer : proposition en voie d'abandon, sans usage pour un profil data hors moteurs Preview 1.

