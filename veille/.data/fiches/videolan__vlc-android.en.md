# videolan/vlc-android

> Official Android port of the VLC player, with the LibVLC module for developers.

## The problem
Playing on Android a variety of formats, codecs and protocols that the system handles poorly.

## What it actually does
A mobile and TV player with a media library and remote access.
LibVLC embeds the VLC engine in other applications, available as `.aar`.
The `buildsystem` scripts compile the native libraries per ABI.

## How it is wired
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

## Trying it
```bash
sudo apt install automake ant autopoint cmake build-essential libtool-bin \
    patch pkg-config protobuf-compiler ragel subversion unzip git \
    openjdk-8-jre openjdk-8-jdk flex python wget
buildsystem/compile.sh -l -a <ABI>
```

## Cost and gotchas
Free, GPL-2.0. Building LibVLC requires Linux and the Android SDK and NDK; contributions go through VideoLAN's GitLab.

## What it is not
Not the desktop VLC.
This GitHub repository is not the place for merge requests or the bug tracker.

## Alternatives
No alternative named in the README.

## For you
Skip: Android development, no direct data or AI use.
