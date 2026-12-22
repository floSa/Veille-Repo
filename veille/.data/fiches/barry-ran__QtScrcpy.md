---
schema: 1
depot: barry-ran/QtScrcpy
source_readme_sha: 5e1515f72b90d6d0
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# barry-ran/QtScrcpy

> **Application** de bureau qui affiche et pilote des appareils Android par USB ou réseau, sans root.

## Le problème
Manipuler un téléphone depuis un PC, ou en piloter plusieurs, est pénible sans miroir d'écran contrôlable.

## Ce que ça fait vraiment
Reprend scrcpy avec Qt : affichage, contrôle clavier et souris, enregistrement et captures.
Des scripts associent des touches à des gestes tactiles.
Le contrôle groupé agit sur plusieurs appareils ; copier-coller, envoi de fichiers et installation d'APK sont possibles.
Rien n'est installé sur l'appareil.

## Comment c'est branché
```mermaid
flowchart TD
  A["Appareil Android"] --> B["ADB et scrcpy-server"]
  B --> C["QtScrcpyCore"]
  C --> D["Décodage FFmpeg"]
  D --> R["Rendu OpenGL"]
  U["Interface Qt"] --> K["keymap"]
  K --> C
```

## Essayer
```bash
git clone --recurse-submodules git@github.com:barry-ran/QtScrcpy.git
./ci/linux/build_for_linux.sh "Release"
```
Des archives précompilées sont disponibles dans les Releases.

## Coût et pièges
Gratuit, Android 5.0 minimum, débogage ADB à activer.
Qt 5.12 au moins pour compiler. Le README promeut aussi QuickMirror, logiciel distinct à version gratuite limitée. 635 issues.

## Ce que ce n'est pas
Pas un émulateur Android : il faut un appareil réel ou déjà accessible.
Le son dépend de sndcpy et d'Android 10 ou plus.

## Alternatives
- Genymobile/scrcpy : le projet d'origine que celui-ci réécrit.

## Pour toi
Pratique pour démontrer ou tester une application mobile avec modèle embarqué ; sinon scrcpy suffit probablement.

