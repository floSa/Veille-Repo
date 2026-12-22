# AlirezaKJ/BetterSoundCloud

> An Electron **desktop app** around the SoundCloud web player, with lyrics, themes and plugins.

## The problem
A browser tab offers neither synced lyrics, nor Discord presence, nor scrobbling.

## What it actually does
Shows the SoundCloud site with LRCLIB lyrics, CSS themes, isolated plugins, Last.fm and Discord.
Skips audio ads between tracks.

## How it is wired
```mermaid
flowchart TD
  IDX["main/index.ts"] --> WIN["window.ts"]
  WIN --> CON["preload/content.ts"]
  IDX --> PLH["plugin-host.ts"]
  PLH --> PLG["resources/plugins"]
  CON --> IPC["shared/ipc.ts"]
  IPC --> IDX
```

## Trying it
No build command documented; download from the releases, and `bettersoundcloud --safe-mode` in case of a blank window.

## Cost and gotchas
Free; unsigned binaries on Windows, no macOS. Sign-in blocks by SoundCloud are not solved.

## What it is not
Not a SoundCloud product.
Not a track downloader in version 0.8.0; skipping ads may breach the terms of use.

## Alternatives
- None cited in the README.

## For you
Skip it: listening comfort, unrelated to your work.
