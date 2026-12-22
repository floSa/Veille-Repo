---
schema: 1
depot: Encryqed/Dumper-7
source_readme_sha: b37e73a26787036a
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée]
verdict: ignorer
---

# Encryqed/Dumper-7

> Générateur de SDK C++ pour les jeux Unreal Engine 4 et 5, destiné aux moddeurs.

## Le problème
Un jeu compilé n'expose pas ses structures internes.
Les reconstituer à la main est long.

## Ce que ça fait vraiment
Une DLL compilée en x64-Release, injectée dans le jeu, lit les structures du moteur et écrit un SDK (par défaut sous C:\Dumper-7).
Les offsets non détectés se surchargent dans Generator.cpp.
Un fichier Dumper-7.ini règle le délai, la touche de déclenchement et le dossier de sortie.

## Comment c'est branché
```mermaid
flowchart TD
  SLN["Dumper-7.sln"] --> ST["Settings"]
  ST --> EN["Engine"]
  PL["Platform"] --> EN
  UT["Utils"] --> EN
  EN --> GN["Generator"]
  GN --> DOC["UsingTheSDK.md"]
```

## Essayer
Aucune commande documentée : compiler en x64-Release puis injecter la DLL. Exemple de configuration du README :
```bash
# Dumper-7.ini
# [Settings]
# SleepTimeout=30
# DumpKey=0x77
```

## Coût et pièges
Windows et Visual Studio. Aucune licence : réutilisation non autorisée par défaut.
L'injection dans un jeu peut enfreindre ses conditions d'utilisation.

## Ce que ce n'est pas
Pas un éditeur de mods clé en main. Des jeux demandent des réglages manuels, et un plantage est possible.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : rétro-ingénierie de jeux, sans lien avec la data ou le MLOps, et sans licence.

