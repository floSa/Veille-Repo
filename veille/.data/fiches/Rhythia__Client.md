---
schema: 1
depot: Rhythia/Client
source_readme_sha: 5c0b31d0611750be
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# Rhythia/Client

> **Jeu de rythme** libre en Godot et C#, où la souris parcourt une grille 3x3.

## Le problème
Les joueurs veulent un jeu de rythme à la souris gratuit et modifiable.
Les autres clients nommés Rhythia ne sont pas affiliés à ce projet.

## Ce que ça fait vraiment
Propose deux clients : une réécriture maintenue, en test précoce, et l'ancien Nightly abandonné.
Charge cartes, skins et replays depuis un dossier utilisateur séparé.
Les scènes Godot chargent les scripts C# de jeu, d'interface et de cartes.

## Comment c'est branché
```mermaid
flowchart TD
  PG["project.godot"] --> SC["scenes"]
  SC --> GA["scripts/game"]
  SC --> UI["scripts/ui"]
  GA --> MP["scripts/map"]
  GA --> UT["scripts/util"]
  UD["user : skins, maps"] --> MP
```

## Essayer
```bash
cd $HOME/Downloads
unzip -d Rhythia linux.zip
cd Rhythia
./Rhythia.x86_64
```

## Coût et pièges
Gratuit ; Windows exige le redistribuable Visual C++. Les cartes ne sont pas incluses.
Développer demande Godot 4.7 .NET, .NET SDK 10 et Git LFS.

## Ce que ce n'est pas
Sans lien avec CAPO Games, Steam Rhythia ni rhythia.com.
Cloner le dépôt ne sert pas à jouer.

## Alternatives
Aucune citée dans le README.

## Pour toi
Ignorer : c'est un jeu, sans brique réutilisable pour de la data ou du MLOps.

