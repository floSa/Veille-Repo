# exebetche/vlsub

> **VLC extension** that searches and downloads subtitles from opensubtitles.org.

## The problem
Manually finding a subtitle synchronised with your video is tedious.

## What it actually does
A single Lua script searches by file hash or by name.
The chosen subtitle is downloaded next to the video and loaded right away.
The interface is translated through XML files, and an opensubtitles account avoids the download limit.

## How it is wired
```mermaid
flowchart TD
  lua["vlsub.lua"] --> loc["locale/*.xml"]
  lua --> search["opensubtitles.org recherche"]
  search --> dl["téléchargement sous-titres"]
  dl --> lua
  read["README.md"] --> lua
```

## Trying it
No documented command: copy `vlsub.lua` into VLC's `lua/extensions` folder, then menu View > VLSub.

## Cost and gotchas
Free. Does not work with VLC 2.1; the README cites versions 2.0 and 2.2.
Last push in 2023, 103 open issues, dependency on an external service that has already changed.

## What it is not
It is neither a subtitle generator nor a transcription tool.

## Alternatives
No alternative named in the README.

## For you
Skip: an unmaintained script, and for transcription you need a speech recognition model.
