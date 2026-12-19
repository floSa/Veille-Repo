# lemomo-ai/lemo-opuscar

> Claude skill that builds an animated film in code, in one of 99 visual styles of your choice.

## The problem
Producing a coherent video (image, voice, music) takes a studio; video generators give an unpredictable style.

## What it actually does
You pick a style from the gallery and describe your subject in one sentence. The agent reads three guides (`DIRECTOR.md`, `TECHNIQUE.md`, the style's `STYLE.md`), then draws each frame in canvas or WebGL, composes the music, adds a synthetic voice and assembles the video. No video generation and no stock images. You can also create and keep your own styles.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart LR
  U["Demande + style"] --> DIR["DIRECTOR.md"]
  DIR --> TECH["TECHNIQUE.md"]
  STY["styles/nom/STYLE.md"] --> TECH
  TECH --> RND["Rendu image par image"]
  RND --> MIX["Voix, musique, mixage"]
  MIX --> OUT["Film 1920x1080"]
```

## Trying it
```bash
claude plugin marketplace add lemomo-ai/lemo-opuscar
claude plugin install lemo-opuscar@lemolab
```

## Cost and gotchas
A film takes 30 to 60 minutes of agent time and a lot of tokens. It needs Node 20+, ffmpeg 7+ (Ubuntu 24.04's 6.1 is too old) and Python 3.11+. Three styles require an image generator that you must provide. Tuned for Claude models, high effort.

## What it is not
Not a list of resources: the films are produced in the repository. Other models may reproduce the styles poorly. The license is not identified by GitHub.

## Alternatives
No alternative named in the README.

## For you
Worth watching: interesting for automated video content, but expensive in tokens and far from data or MLOps work.
