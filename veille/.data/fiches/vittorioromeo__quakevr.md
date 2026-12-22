---
schema: 1
depot: vittorioromeo/quakevr
source_readme_sha: d4744efb3eb7f971
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [GPU]
cout: payant
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# vittorioromeo/quakevr

> **Mod de réalité virtuelle** pour Quake (1996), avec interactions physiques, pour joueurs PCVR.

## Le problème
Le Quake d'origine n'a ni gestes, ni corps, ni interactions adaptés à un casque.

## Ce que ça fait vraiment
Reconstruit Quake VR sur le moteur Ironwail avec OpenXR.
Ajoute doubles armes, mêlée, lancer, natation, escalade, ragdolls et cartes relumiérées.
Un installeur lit ta copie de Quake sans la modifier.
Les scripts QuakeC sont compilés avec FTEQCC.

## Comment c'est branché
```mermaid
flowchart TD
  Q["Quake/"] --> VR["Quake/vr (OpenXR)"]
  Q --> TP["Quake/thirdparty"]
  FT["Tools/fteqcc"] --> QC["QC/ad"]
  QC --> QV["quakevr/"]
  IN["Installer/src"] --> RL["Misc/release"]
  RL --> WN["Windows/OpenXR et SDL2"]
```

## Essayer
```bash
msbuild Windows\VisualStudio\ironwail.sln -p:Configuration=Release -p:Platform=x64 -p:QvrQcCompiler= -m
dotnet build Installer\QuakeVR.Installer.sln
```

## Coût et pièges
Quake complet à acheter, PC Windows x64 avec OpenGL 4.3 et casque PCVR.
Testé seulement sur Meta Quest 3 via Virtual Desktop ; multijoueur en cours.

## Ce que ce n'est pas
Pas un jeu autonome sur casque.
Les sauvegardes de l'ancien Quake VR ne sont pas reprises.

## Alternatives
- quakevr-old : version antérieure sur QuakeSpasm-Spiked et OpenVR.

## Pour toi
Ignorer : jeu en réalité virtuelle, sans rapport avec un travail data ou IA.

