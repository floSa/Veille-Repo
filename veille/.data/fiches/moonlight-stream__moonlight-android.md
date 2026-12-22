---
schema: 1
depot: moonlight-stream/moonlight-android
source_readme_sha: bcdeeb242daea1b9
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# moonlight-stream/moonlight-android

> **Client Android de streaming de jeux depuis un PC sous Sunshine ou GameStream.**

## Le problème
Jouer depuis son téléphone aux jeux installés sur son PC demande un flux à faible latence.

## Ce que ça fait vraiment
Découvre et appaire l'hôte, puis reçoit le flux vidéo et audio.
Décode avec MediaCodec et renvoie les entrées tactiles ou manette.
Fonctionne en local ou par Internet, avec un coeur natif en C.

## Comment c'est branché
```mermaid
flowchart TD
  view["AppView"] --> pair["PairingManager"]
  pair --> http["NvHTTP"]
  view --> conn["NvConnection"]
  conn --> bridge["MoonBridge"]
  bridge --> core["moonlight-core"]
  conn --> video["MediaCodecDecoderRenderer"]
```

## Essayer
```bash
git submodule update --init --recursive
```
Puis compiler avec Android Studio ou Gradle ; binaires sur les boutiques et F-Droid.

## Coût et pièges
Gratuit sous GPL-3.0. Il faut un PC hôte ; compiler demande le NDK.

## Ce que ce n'est pas
Pas le serveur : seulement le client.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : loisir personnel, sans rapport avec un travail data.

