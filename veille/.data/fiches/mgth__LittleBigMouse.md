---
schema: 1
depot: mgth/LittleBigMouse
source_readme_sha: f3d8dba4d53ecd8c
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# mgth/LittleBigMouse

> **Utilitaire qui corrige le passage de la souris** entre écrans de densités différentes.

## Le problème
Entre un écran 4K et un Full HD, le curseur saute ou se bloque au franchissement.

## Ce que ça fait vraiment
Place les écrans selon leurs tailles physiques et recalcule la position de sortie du curseur.
Résistance aux bords, bouclage d'écran, réglage de luminosité et couleurs.
Raccourci de secours sous Windows.
Portage Linux expérimental via evdev/uinput.

## Comment c'est branché
Le README indique que le daemon Rust a remplacé le hook C++ ; l'analyse du code est antérieure sur ce point.
```mermaid
flowchart TD
  MON["MonitorsService"] --> LAY["DisplayLayout"]
  UI["Ui.Avalonia"] --> LAY
  LAY --> ZON["Zones"]
  UI --> REM["Remote"]
  REM --> DMN["daemon de hook"]
  DMN --> ZON
```

## Essayer
```bash
paru -S littlebigmouse
git clone --recursive https://github.com/mgth/LittleBigMouse.git
./run-lbm.sh
```

## Coût et pièges
Gratuit (GPL-3.0). .NET 10 requis. Sous Linux, l'appartenance au groupe `input` permet à tout programme de lire clavier et souris. littlebigmouse.com n'est pas officiel et diffuse des logiciels malveillants.

## Ce que ce n'est pas
Ce n'est pas un partage de souris entre plusieurs machines.
Sous Linux, c'est encore expérimental.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer sauf gêne avec des écrans mixtes : utilitaire de poste, sans lien avec la data.

