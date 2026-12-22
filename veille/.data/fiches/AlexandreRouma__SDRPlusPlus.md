---
schema: 1
depot: AlexandreRouma/SDRPlusPlus
source_readme_sha: 426636da17887d1c
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# AlexandreRouma/SDRPlusPlus

> **Logiciel de radio logicielle** multiplateforme et modulaire, pour récepteurs SDR.

## Le problème
Les logiciels SDR sont souvent lourds ou liés à un seul système ou matériel.

## Ce que ça fait vraiment
Affiche le spectre en cascade et gère plusieurs VFO.
DSP accéléré par SIMD.
Sources matérielles, décodeurs, sorties audio et enregistreur sous forme de modules.
Fonctionne sous Windows, Linux, macOS et BSD.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["src/main.cpp"] --> CORE["core/src"]
  SRC["source_modules"] --> CORE
  CORE --> DEC["decoder_modules"]
  DEC --> SINK["sink_modules"]
  MISC["misc_modules"] --> CORE
  CM["CMakeLists.txt"] --> CORE
```

## Essayer
```bash
sudo apt install path/to/the/sdrpp_debian_amd64.deb
mkdir build
cd build
cmake ..
make -j<N>
sudo make install
```

## Coût et pièges
Gratuit (GPL-3.0). Récepteur SDR et pilotes nécessaires. Ne pas utiliser le paquet `sdrpp` des distributions.

## Ce que ce n'est pas
Ce n'est pas un pilote matériel.
Plusieurs décodeurs sont inachevés.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer sauf loisir radio : aucun usage pour un travail data ou MLOps courant.

