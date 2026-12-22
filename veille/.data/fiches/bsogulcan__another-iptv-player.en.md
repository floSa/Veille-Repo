# bsogulcan/another-iptv-player

> **Free IPTV player** for Xtream Codes and M3U playlists, providing no content.

## The problem
Playing an IPTV subscription requires a player with no ads or tracking, with resume and subtitles.

## What it actually does
Plays TV, films and series through the mpv engine.
Handles PiP, offline downloads, favorites, parental control.
Remembers tracks and subtitle settings per item.
Is being rewritten as native clients; the original Flutter application is deprecated.

## How it is wired
```mermaid
flowchart TD
  SD["shared/design"] --> IOS["apps/ios"]
  SD --> AND["apps/android"]
  SDOC["shared/docs"] --> MAC["apps/macos"]
  SDOC --> TIZ["apps/tizen"]
  NEXT["docs/app Next.js"] --> COMP["docs/components"]
```

## Trying it
No command documented: download the version for your platform from the Releases, then enter your credentials or a playlist.

## Cost and gotchas
The IPTV service is yours to bring. Use only with an authorized legal provider.
Rewrite in progress: coverage per platform may vary.

## What it is not
Not an IPTV provider: hosts and distributes nothing.
No telemetry or advertising announced.

## Alternatives
None cited in the README.

## For you
Skip: consumer application with no building block useful to data or AI work.
