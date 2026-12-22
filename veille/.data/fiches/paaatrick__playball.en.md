# paaatrick/playball

> **Terminal client** to follow MLB baseball games live, discreetly.

## The problem
The official interfaces are graphical and conspicuous.
Sometimes you want to keep an eye on a game from a terminal.

## What it actually does
It displays schedule, standings and live play-by-play, driven by the keyboard.
Colours, favourite teams, terminal title and live delay are set with `playball config`.
The World Baseball Classic is also available.

## How it is wired
```mermaid
flowchart TD
  BIN["bin/playball.js"] --> CLI["src/cli.js"]
  CLI --> MAIN["src/main.js"]
  CLI --> CFG["src/config.js"]
  MAIN --> STORE["src/store/index.js"]
  STORE --> GAMES["src/features/games.js"]
  MAIN --> APP["src/components/App.jsx"]
  APP --> LIVE["src/components/LiveGame.jsx"]
```

## Trying it
```bash
npx playball
npm install -g playball
docker run -it --rm paaatrick0/playball
```

## Cost and gotchas
Free, with Node or Docker. Under Docker, the time is US Eastern unless `TZ` is set.

## What it is not
Not a video or audio stream. MLB and World Baseball Classic only.

## Alternatives
None cited in the README apart from the official MLB services.

## For you
Skip from a data standpoint, except as a short example of a terminal interface with React and Ink if you are building one.
