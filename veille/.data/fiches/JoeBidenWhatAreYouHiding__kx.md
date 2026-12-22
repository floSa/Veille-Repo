---
schema: 1
depot: JoeBidenWhatAreYouHiding/kx
source_readme_sha: f7e3f5fc3fc09f9a
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# JoeBidenWhatAreYouHiding/kx

> **Mod Kaiserredux** pour Hearts of Iron IV, installé à la main par les joueurs depuis GitHub.

## Le problème
Les joueurs veulent la version GitHub du mod sans passer par le Workshop Steam.
La mise à jour manuelle par archive est fastidieuse.

## Ce que ça fait vraiment
Fournit les fichiers d'un mod : règles, focus, événements, carte, interface, textes et sons.
L'installation consiste à copier le contenu dans un mod vide créé par le lanceur du jeu.
Le clone via GitHub Desktop permet de mettre à jour en un clic.

## Comment c'est branché
```mermaid
flowchart TD
  DE["descriptor.mod"] --> HO["Lanceur Hearts of Iron IV"]
  HO --> HI["history pays et unités"]
  MA["map carte"] --> HI
  HI --> CO["common focus et décisions"]
  CO --> EV["events événements"]
  EV --> LO["localisation textes"]
  CO --> IF["interface écrans"]
```

## Essayer
```bash
git clone https://github.com/JoeBidenWhatAreYouHiding/kx.git
```
Le clone se fait dans le dossier mod de Documents, pas dans le dossier mod de Steam.

## Coût et pièges
Il faut posséder Hearts of Iron IV. Le fichier descripteur peut devoir être édité si le dossier Documents est ailleurs.

## Ce que ce n'est pas
Ce n'est pas un jeu autonome ni un outil de modding générique.
Aucune licence n'est déclarée, donc pas de réutilisation des contenus présumée.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : contenu de jeu vidéo, rien à transposer dans un projet data ou IA.

