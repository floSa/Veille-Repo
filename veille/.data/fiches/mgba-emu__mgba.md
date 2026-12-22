---
schema: 1
depot: mgba-emu/mgba
source_readme_sha: 0becd59a16337833
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# mgba-emu/mgba

> **Émulateur Game Boy Advance, Game Boy et Game Boy Color, scriptable en Lua.**

## Le problème
Jouer ou déboguer des programmes Game Boy sans la console demande un émulateur précis.

## Ce que ça fait vraiment
Émule les trois consoles avec sauvegardes d'état, retour arrière et enregistrement vidéo.
Offre des interfaces Qt et SDL, un débogueur en ligne de commande et un stub GDB.
Permet le script Lua et existe comme coeur RetroArch.

## Comment c'est branché
```mermaid
flowchart TD
  Qt["platform/qt"] --> Core["src/core"]
  SDL["platform/sdl"] --> Core
  Core --> GBA["src/gba"]
  Core --> GB["src/gb"]
  GBA --> ARM["src/arm"]
  Core --> Lua["src/script"]
  Dbg["src/debugger"] --> Core
```

## Essayer
```bash
mkdir build
cd build
cmake -DCMAKE_INSTALL_PREFIX:PATH=/usr ..
make
sudo make install
```

## Coût et pièges
Gratuit sous MPL-2.0. Qt, SDL, FFmpeg ou Lua sont optionnels et désactivent des fonctions s'ils manquent.

## Ce que ce n'est pas
Ne fournit pas de jeux.
Le multijoueur en réseau est seulement prévu.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer pour le métier, sauf si tu veux un environnement scriptable pour une expérience d'apprentissage par renforcement.

