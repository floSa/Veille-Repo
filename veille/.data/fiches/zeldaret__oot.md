---
schema: 1
depot: zeldaret/oot
source_readme_sha: 6ce0355047b8db65
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [version de Python]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# zeldaret/oot

> **Décompilation d'Ocarina of Time** en C, pour étude et modding, sans les ressources du jeu.

## Le problème
Le jeu n'existe qu'en ROM binaire : impossible de le comprendre ou de le modifier proprement sans code source.

## Ce que ça fait vraiment
Reconstruit un code source qui recompile des ROM identiques aux originales pour de nombreuses versions (NTSC, PAL, GameCube, iQue), avec contrôle par MD5. Les ressources sont extraites de ta propre ROM.

## Comment c'est branché
```mermaid
flowchart TD
  base["baseroms/"] --> make["Makefile"]
  tools["tools/ compilateurs"] --> make
  inc["include/"] --> code["src/code"]
  code --> spec["spec/"]
  over["src/overlays"] --> spec
  spec --> ld["linker_scripts/makerom.ld"]
  make --> ld
```

## Essayer
```bash
git clone https://github.com/zeldaret/oot.git
cd oot
make setup VERSION=ntsc-1.0
make VERSION=ntsc-1.0
```

## Coût et pièges
Il faut posséder une copie du jeu, Python 3.10+, des binutils MIPS et Linux ou WSL. Aucune licence déclarée.

## Ce que ce n'est pas
Pas un portage PC. Chantier en cours : le code peut changer fortement et certaines parties ne sont pas encore déplaçables.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : curiosité de rétro-ingénierie, sans réemploi en data et juridiquement floue faute de licence.

