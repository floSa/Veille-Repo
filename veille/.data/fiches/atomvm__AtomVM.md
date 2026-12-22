---
schema: 1
depot: atomvm/AtomVM
source_readme_sha: 5813727c3034da3d
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# atomvm/AtomVM

> **Petite machine virtuelle BEAM** pour faire tourner Erlang et Elixir sur microcontrôleurs.

## Le problème
La VM Erlang standard est trop lourde pour un microcontrôleur.

## Ce que ça fait vraiment
Exécute des modules BEAM compilés, non modifiés, sur ESP32, STM32, Raspberry Pi Pico, navigateurs, Linux et macOS.
Implémente un sous-ensemble de la VM Erlang avec une bibliothèque standard réduite.
Les bibliothèques sont empaquetées en fichiers .avm.

## Comment c'est branché
```mermaid
flowchart TD
  E["libs/estdlib"] --> K["tools/packbeam"]
  X["libs/exavmlib"] --> K
  EX["examples"] --> K
  K --> L["src/libAtomVM"]
  L --> P["src/platforms"]
  M["CMakeModules"] --> L
```

## Essayer
```bash
mkdir build
cd build
cmake ..
make
./src/AtomVM ./examples/erlang/hello_world.avm
```

## Coût et pièges
Compilation avec CMake, gperf, erlc, elixirc et rebar3. Utiliser les versions v0.6.x, main peut être instable.

## Ce que ce n'est pas
Pas une VM Erlang complète : `on_load`, traçage et certaines fonctions manquent.
Un projet existant peut ne pas fonctionner tel quel.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer sauf projet IoT en Erlang ou Elixir : l'embarqué fonctionnel ne sert pas les pipelines data ou IA.

