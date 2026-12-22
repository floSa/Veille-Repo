---
schema: 1
depot: StrikerX3/Ymir
source_readme_sha: 1e2d4aa5766313f8
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# StrikerX3/Ymir

> Émulateur Sega Saturn en cours de développement, pour joueurs et passionnés de rétro.

## Le problème
La Saturn est une console complexe à émuler, et le matériel d'origine vieillit.

## Ce que ça fait vraiment
Il charge des images disque CHD, BIN+CUE, ISO et autres, détecte la ROM BIOS et la région, gère deux manettes, les sauvegardes d'état et le retour arrière. Un débogueur est en chantier. La logique d'émulation vit dans une bibliothèque séparée, utilisée par le frontend SDL3, un désassembleur et un bac à sable.

## Comment c'est branché
```mermaid
flowchart TD
  CM["CMakeLists.txt"] --> CORE["libs/ymir-core"]
  VC["vcpkg.json"] --> CM
  CORE --> SDL["apps/ymir-sdl3"]
  CORE --> DASM["apps/ymdasm"]
  CORE --> SBX["apps/ymir-sandbox"]
  TST["tests/ymir-core-tests"] --> CORE
```

## Essayer
```bash
ymir-sdl3 --help
ymir-sdl3 > out.txt
```

## Coût et pièges
Gratuit, GPL-3.0. Il faut fournir soi-même la ROM BIOS. Sous Windows, le redistribuable Visual C++ est obligatoire.

## Ce que ce n'est pas
Ce n'est pas un émulateur terminé, ni fourni avec des jeux ou des ROM. Le chargement direct de fichiers .elf n'est pas pris en charge.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : loisir sans lien avec la donnée ou le ML.

