---
schema: 1
depot: widelands/widelands
source_readme_sha: d27259cd7077a501
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# widelands/widelands

> Jeu de stratégie en temps réel libre inspiré de Settlers II, pour joueurs.

## Le problème
Il manquait un jeu de construction et de stratégie dans cet esprit, libre et jouable en réseau.

## Ce que ça fait vraiment
Il propose des campagnes en solo et un mode multijoueur.
Le moteur C++ charge peuples, cartes et campagnes décrits par des scripts Lua.
Il se compile sous Linux, Windows et macOS.

## Comment c'est branché
```mermaid
flowchart TD
  cm["CMakeLists.txt"] --> logic["src/logic"]
  ui["src/ui"] --> gfx["src/graphic"]
  logic --> lua["src/scripting"]
  lua --> tribes["data/tribes"]
  lua --> camp["data/campaigns"]
```

## Essayer
```bash
./install-dependencies.sh
./compile.sh -r -w
./widelands
```

## Coût et pièges
Gratuit ; la compilation demande SDL2, Asio, GLEW et d'autres bibliothèques.

## Ce que ce n'est pas
Pas un moteur générique.
Le projet refuse les contributions produites par IA.

## Alternatives
Aucune nommée dans le README, hors le jeu d'origine qui l'inspire.

## Pour toi
À ignorer : un jeu, et il refuse le code généré par IA.

