---
schema: 1
depot: likelikeslike/ViPER4Android
source_readme_sha: 5acfe4896f60c565
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# likelikeslike/ViPER4Android

> **Interface Material 3** pour le moteur d'effets audio ViPER4Android sur Android rooté.

## Le problème
Le moteur ViPER4Android FX a besoin d'une interface pour régler ses effets. Il faut aussi garder des réglages différents selon le casque ou l'enceinte.

## Ce que ça fait vraiment
L'application pilote égaliseurs, compresseurs, convolution et spatialisation, en mode global ou par application. Elle mémorise un profil par périphérique audio. Un script convertit les anciens préréglages au format JSON v2.1.

## Comment c'est branché
```mermaid
flowchart TD
  make["Makefile"] --> gradle["build.gradle.kts"]
  gradle --> app["app/build.gradle.kts"]
  app --> src["app/src : interface et DSP"]
  res["app/res-template"] --> src
  conv["tools/convert_preset.py"] --> src
```

## Essayer
```bash
python3 tools/convert_preset.py preset.json --to 2.1 -o preset.v2.json
```

## Coût et pièges
Le module Magisk ViPERFX_RE doit être flashé, donc un appareil rooté. Le mode par application exige root ou une installation en application système.

## Ce que ce n'est pas
Ce n'est pas le moteur audio seul suffisant à l'installation de l'APK : sans le pilote, les effets ne s'appliquent pas.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : réglage audio pour téléphone rooté, sans rapport avec la data, et le root fragilise un appareil de travail.

