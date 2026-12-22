---
schema: 1
depot: ThirteenAG/GTAIV.EFLC.FusionFix
source_readme_sha: 682986fd855af770
ecrite_le: 2026-12-22
nature: extension
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# ThirteenAG/GTAIV.EFLC.FusionFix

> Correctif communautaire pour GTA IV sur PC : bugs, rendu et options modernes.

## Le problème
Le portage PC de GTA IV souffre de bugs liés à la fréquence d'images et au rendu.
Plusieurs effets présents sur console y ont disparu.

## Ce que ça fait vraiment
S'injecte dans le jeu et ajoute des options au menu : affichage, ombres, anticrénelage, API graphique.
Corrige des scripts de missions, des modèles, des répliques et des shaders.
Des scripts compilent shaders, textes GXT et archives IMG puis assemblent la publication.

## Comment c'est branché
```mermaid
flowchart TD
  SRC["source ixx"] --> R["release.bat"]
  SH["resources shaders"] --> BS["buildshaders.bat"]
  BS --> R
  GXT["source/gxt"] --> GC["GXTCompiler"]
  GC --> R
  PM["premake5.lua"] --> SRC
```

## Essayer
```bash
WINEPREFIX="$HOME/.steam/steam/steamapps/compatdata/12210/pfx" winecfg
```

## Coût et pièges
Gratuit, mais il faut posséder GTA IV Complete Edition. Sous Proton ou Wine, forcer le chargement de `dinput8.dll`.
Les anciennes versions du jeu demandent un module complémentaire.

## Ce que ce n'est pas
Pas compatible avec le multijoueur, et les dérivés destinés au multijoueur sont interdits.
Aucune aide n'est donnée aux copies illégales.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : modification de jeu vidéo, sans lien avec un travail data ou IA.

