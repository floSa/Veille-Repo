---
schema: 1
depot: hedge-dev/UnleashedRecomp
source_readme_sha: 2f67af787a595778
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [GPU]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# hedge-dev/UnleashedRecomp

> **Portage PC non officiel** de Sonic Unleashed Xbox 360 par recompilation statique.

## Le problème
Ce jeu n'a pas de version PC, et l'émulation provoque des saccades et limite les réglages.

## Ce que ça fait vraiment
XenonRecomp et XenosRecomp convertissent le code PowerPC et les shaders en C++ et HLSL.
Un nouveau moteur de rendu apporte haute résolution, ultralarge, hautes fréquences et mods.
Un installateur intégré demande les fichiers de ta copie du jeu.

## Comment c'est branché
```mermaid
flowchart TD
  xenon["tools/XenonRecomp"] --> patch["UnleashedRecomp/patches"]
  xenos["tools/XenosRecomp"] --> gpu["UnleashedRecomp/gpu"]
  inst["UnleashedRecomp/install"] --> app["app.cpp"]
  app --> gpu
  app --> ui["UnleashedRecomp/ui"]
```

## Essayer
Aucune commande documentée : télécharger la release, l'extraire et lancer l'exécutable.

## Coût et pièges
Il faut posséder le jeu Xbox 360 (US ou EU), la mise à jour, et le matériel pour l'extraire. CPU AVX, GPU D3D12 ou Vulkan 1.2, 8 Go de RAM.

## Ce que ce n'est pas
Aucune donnée du jeu n'est fournie.
Des saccades et des bogues à haute fréquence d'images subsistent.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : prouesse de rétro-ingénierie ludique, sans application data ou IA.

