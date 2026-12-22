---
schema: 1
depot: facebook/hermes
source_readme_sha: 64a7dbce19a64c89
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# facebook/hermes

> **Moteur JavaScript** optimisé pour le démarrage rapide des applications React Native.

## Le problème
Analyser et compiler le JavaScript au lancement ralentit le démarrage sur mobile.

## Ce que ça fait vraiment
Compile à l'avance le code en bytecode compact, après analyse et optimisation.
Une machine virtuelle l'exécute, exposée par les API JSI et hermes.
Un CLI permet de lancer un script isolément.
Pour React Native, des versions précompilées s'activent sans les sources.

## Comment c'est branché
```mermaid
flowchart TD
  parser["lib/Parser"] --> sema["lib/Sema"]
  sema --> opt["lib/Optimizer"]
  opt --> bc["lib/BCGen"]
  bc --> vm["lib/VM"]
  jsi["API/jsi"] --> api["API/hermes"]
  api --> vm
```

## Essayer
```bash
git clone https://github.com/facebook/hermes.git
cmake -S hermes -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build ./build
echo "'use strict'; function hello() { print('Hello World'); } hello();" | ./bin/hermes
```

## Coût et pièges
Gratuit, mais la compilation demande un outillage C++, CMake et Ninja.
Chaque version vise une version précise de React Native : un décalage peut faire planter l'application.

## Ce que ce n'est pas
Pas un remplaçant de Node.js côté serveur.
Sans intérêt direct hors React Native, sauf à étudier les moteurs.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : brique interne du mobile React Native, hors du champ data et IA.

