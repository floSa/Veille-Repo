---
schema: 1
depot: videolan/vlc-android
source_readme_sha: 751fe0e96bd39a51
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence copyleft]
verdict: ignorer
---

# videolan/vlc-android

> Portage Android officiel du lecteur VLC, avec le module LibVLC pour développeurs.

## Le problème
Lire sur Android des formats, codecs et protocoles variés que le système gère mal.

## Ce que ça fait vraiment
Lecteur mobile et TV avec base de médias et accès distant.
LibVLC embarque le moteur VLC dans d'autres applications, disponible en `.aar`.
Les scripts de `buildsystem` compilent les bibliothèques natives par ABI.

## Comment c'est branché
```mermaid
flowchart TD
  AP["application/app"] --> VA["application/vlc-android"]
  AP --> TV["application/television"]
  VA --> ML["medialibrary"]
  VA --> LV["libvlc"]
  ML --> LV
  BS["buildsystem compile.sh"] --> LV
  BS --> ML
```

## Essayer
```bash
sudo apt install automake ant autopoint cmake build-essential libtool-bin \
    patch pkg-config protobuf-compiler ragel subversion unzip git \
    openjdk-8-jre openjdk-8-jdk flex python wget
buildsystem/compile.sh -l -a <ABI>
```

## Coût et pièges
Gratuit, GPL-2.0. Compiler LibVLC demande Linux, SDK et NDK Android ; les contributions passent par le GitLab de VideoLAN.

## Ce que ce n'est pas
Pas le VLC de bureau.
Ce dépôt GitHub n'est pas le lieu des merge requests ni du bugtracker.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : développement Android, aucun usage data ou IA direct.

