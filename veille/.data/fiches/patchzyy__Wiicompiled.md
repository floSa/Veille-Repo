---
schema: 1
depot: patchzyy/Wiicompiled
source_readme_sha: 10b53aa23dec0247
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [GPU]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# patchzyy/Wiicompiled

> **Portage PC natif** de Mario Kart Wii par recompilation statique, sans émulateur.

## Le problème
Jouer au titre sur PC passe d'ordinaire par un émulateur, limité à 60 images par seconde.

## Ce que ça fait vraiment
Traduit le code PowerPC de ton image disque en C++, compilé sur ta machine.
Images interpolées, ratio libre, haute résolution et manettes configurables.
Profil séparé pour le mod Retro Rewind.

## Comment c'est branché
```mermaid
flowchart TD
  PROJ["projects/ recomp.yml"] --> TR["translator/src"]
  TR --> RT["runtime/src"]
  INC["runtime/include"] --> RT
  COM["Launcher Setup.Common"] --> TR
  COM --> WIN["Launcher Windows"]
```

## Essayer
```bash
dotnet build translator/Translator.sln -c Release
```

## Coût et pièges
Il faut une copie PAL, NTSC-U ou NTSC-J dumpée par toi, environ 20 Go de disque et une compilation longue.
Interpolation encore expérimentale.

## Ce que ce n'est pas
Ce n'est pas un émulateur et aucun contenu Nintendo n'est fourni.
La version NTSC-K est refusée.

## Alternatives
Aucune citée comme remplaçante ; Wheel Wizard est l'enveloppe graphique conseillée.

## Pour toi
À ignorer, car c'est un portage de jeu, intéressant en ingénierie mais sans usage data ou IA.

