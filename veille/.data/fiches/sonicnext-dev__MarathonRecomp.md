---
schema: 1
depot: sonicnext-dev/MarathonRecomp
source_readme_sha: 8390b7bf1696853e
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

# sonicnext-dev/MarathonRecomp

> **Portage** PC non officiel de Sonic the Hedgehog (2006) Xbox 360 par recompilation statique.

## Le problème
Le jeu n'existe que sur consoles anciennes et ne tourne pas nativement sur PC.

## Ce que ça fait vraiment
Convertit le code PowerPC et les shaders en C++ et HLSL avec XenonRecomp et XenosRecomp.
Fonctionne sous Windows, Linux et macOS, avec correctifs optionnels.
Les fichiers du jeu sont fournis par l'utilisateur.

## Comment c'est branché
```mermaid
flowchart TD
  CFG["config/"] --> LIB["MarathonRecompLib/"]
  LIB --> APP["app.cpp"]
  APP --> GPU["gpu/"]
  APP --> HID["hid/"]
  APP --> PAT["patches/"]
  APP --> OS["os/"]
```

## Essayer
Aucune commande pour installer : télécharger la release et lancer l'exécutable (`--install` relance l'installateur).

## Coût et pièges
Il faut une copie légale Xbox 360 et savoir l'extraire ; GPU Direct3D 12, Vulkan 1.2 ou Metal 3, 8 Go de mémoire.

## Ce que ce n'est pas
Aucun fichier du jeu n'est inclus.
La version PS3 n'est pas utilisable.

## Alternatives
Non documenté (Zelda 64: Recompiled est cité comme exemple de même technique pour un autre jeu).

## Pour toi
À ignorer : intérêt ludique et technique de rétro-ingénierie, sans usage en data ou IA.

