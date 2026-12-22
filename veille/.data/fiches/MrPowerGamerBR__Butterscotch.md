---
schema: 1
depot: MrPowerGamerBR/Butterscotch
source_readme_sha: e00b15d96a436d29
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# MrPowerGamerBR/Butterscotch

> **Réimplémentation open source du lecteur GameMaker: Studio pour jouer sur de nombreuses plateformes.**

## Le problème
Un jeu GameMaker: Studio ne tourne que là où son éditeur l'a porté. Les consoles anciennes et les architectures rares en sont privées.

## Ce que ça fait vraiment
Exécute le bytecode des jeux compilés pour la VM (WAD 8 à 17). Des builds existent pour Windows, macOS, Linux, BSD, Haiku, PS2, PS3, Vita, Switch, Web, Android et webOS. Des options en ligne de commande tracent, profilent et désassemblent le GML. Tu fournis tes propres fichiers de jeu.

## Comment c'est branché
```mermaid
flowchart TD
  CM["CMakeLists.txt"] --> BR["src/binary_reader.c"]
  BR --> PH["src/physics - Box2D"]
  BR --> AU["src/audio_system.h"]
  AU --> FM["src/fmod"]
  CM --> P2["src/ps2"]
  CM --> AD["src/android"]
  TE["tests/tests.conf"] --> BR
```

## Essayer
```bash
mkdir build && cd build
cmake -DBACKEND=glfw3 -DCMAKE_BUILD_TYPE=Debug ..
make
./butterscotch /path/to/data.win
```

## Coût et pièges
Gratuit. La prise en charge du bytecode est en cours : un jeu au format compatible peut quand même échouer. Performances très faibles sur PS2 quand beaucoup d'instances sont à l'écran.

## Ce que ce n'est pas
Ne lance pas les jeux compilés en YYC ou GMRT (code natif), ni ceux antérieurs à GameMaker 1.0.198. Ne fournit aucun jeu. Seule extension externe prise en charge : FMOD.

## Alternatives
- UndertaleModTool : pour modifier les données de jeu plutôt que les exécuter.
- OpenGM : projet similaire cité par le README.
- reGML : autre projet proche cité.

## Pour toi
À ignorer pour un usage data ou IA : c'est un projet de rétro-compatibilité de jeux, intéressant surtout comme exemple d'interpréteur de bytecode en C.

