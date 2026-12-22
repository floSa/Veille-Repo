---
schema: 1
depot: n64decomp/sm64
source_readme_sha: e4ba8e43058e5002
ecrite_le: 2026-12-22
nature: doc
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [dernier commit ancien]
verdict: ignorer
---

# n64decomp/sm64

> **Décompilation en C de Super Mario 64, pour passionnés de rétro-ingénierie et de portage.**

## Le problème
Comprendre ou modifier un jeu N64 distribué en binaire seul est très difficile.
Sans source, ni portage ni étude.

## Ce que ça fait vraiment
Fournit le code qui recompile des ROM identiques au bit près (versions jp, us, eu, sh, cn).
Les ressources sont extraites d'une ROM que tu fournis.
Le nommage et la documentation du code restent en cours.

## Comment c'est branché
```mermaid
flowchart TD
  EXT["extract_assets.py"] --> LV["levels"]
  EXT --> AC["actors"]
  LV --> GAME["src/game"]
  AC --> GAME
  GAME --> ENG["src/engine"]
  MK["Makefile"] --> TL["tools"]
  TL --> GAME
```

## Essayer
```bash
sudo apt install -y binutils-mips-linux-gnu build-essential git pkgconf python3
git clone https://github.com/n64decomp/sm64.git
make VERSION=jp -j4
docker build -t sm64 .
```

## Coût et pièges
Une copie du jeu est nécessaire (`baserom.VERSION.z64`).
La licence CC0 affichée ne donne aucun droit sur le contenu de Nintendo.

## Ce que ce n'est pas
Pas un jeu jouable tel quel ni un portage PC.
Plus de mise à jour depuis début 2024.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : curiosité de rétro-ingénierie ; l'environnement de jeu n'intéresse qu'un projet précis d'apprentissage par renforcement.

