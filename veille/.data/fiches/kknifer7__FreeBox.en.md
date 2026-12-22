# kknifer7/FreeBox

> **Desktop video player** compatible with TVBox, with source auditing, documented in Chinese.

## The problem
The TVBox ecosystem is designed for Android.
On PC, you otherwise need an emulator, slow and limited.

## What it actually does
Reads imported sources (jar, js) or TVBox sources relayed by the 影视-K mobile application over the local network.
Audits every site of a source and flags those that don't respond, with the reason.
Handles live streams, subtitles, danmaku, ad filtering and the VLC and mpv players.

## How it is wired
```mermaid
flowchart TD
  SG["settings.gradle"] --> BG["build.gradle"]
  BG --> SM["src/main"]
  ST["src/test"] --> SM
  BG --> WX["resources/wix (MSI)"]
  BG --> AI["resources/appimagetool"]
  UP["upgrade-config.json"] --> SM
```

## Trying it
No documented command. Download the installer from the Releases, then install a supported player.

## Cost and gotchas
Free. No content included: the sources come from third parties, with a legal risk that the licence leaves to the user.
A licence supplement is added to GPL-3.0 and prevails in case of conflict.

## What it is not
Not a streaming service.
TVBox jar sources do not run on PC without the associated Android application.

## Alternatives
- kknifer7/TV-K: companion Android application, rather a complement.

## For you
Skip: a consumer media player depending on sources of uncertain status, no data use.
