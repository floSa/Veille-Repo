---
schema: 1
depot: par274/sharpemu
source_readme_sha: 5d5504699c54456d
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [GPU]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# par274/sharpemu

> **Émulateur expérimental de PlayStation 5** pour Windows et Linux, écrit en C#.

## Le problème
Étudier l'architecture de la console sans matériel dédié est impossible.

## Ce que ça fait vraiment
Charge le `eboot.bin` de jeux réels et exécute leurs instructions CPU natives.
Traite partiellement le GPU, avec sortie Vulkan.
Mode de rétrocompatibilité PS4 expérimental.
Interface graphique et ligne de commande.

## Comment c'est branché
```mermaid
flowchart TD
  GUI["SharpEmu.GUI"] --> CORE["SharpEmu.Core"]
  CORE --> HLE["SharpEmu.HLE"]
  HLE --> LIBS["SharpEmu.Libs"]
  LIBS --> SH["ShaderCompiler"]
  TST["tests"] --> LIBS
```

## Essayer
```bash
git clone https://github.com/sharpemu/sharpemu.git
dotnet build
./SharpEmu "/path/to/game/eboot.bin" --log-to-file
```

## Coût et pièges
Gratuit (GPL-2.0). GPU Vulkan et pilotes récents requis ; jeux obtenus légalement depuis ta console. Seul sharpemu.app est officiel.

## Ce que ce n'est pas
Ce n'est pas un moyen de jouer confortablement : compatibilité et performances variables.
Aucun firmware ni jeu fourni.

## Alternatives
- sharpemu/sharpemu-mac : version macOS maintenue à part.

## Pour toi
Ignorer : émulation de console, hors du champ data et IA.

