# d07RiV/diabloweb

> **Browser port of Diablo 1 in WebAssembly, for nostalgic players.**

## The problem
The original game targets old systems.
Replaying it on a phone or in a browser is not possible without a port.

## What it actually does
The code derived from devilution is compiled to WebAssembly and run in a worker.
A React application loads the MPQ files, passes on events and plays the sound.
The shareware version is playable; the full game requires your own DIABDAT.MPQ.

## How it is wired
```mermaid
flowchart TD
  idx["src/index.js"] --> app["src/App.js"]
  app --> ld["api/loader.js"]
  ld --> gw["game.worker.js"]
  gw --> wasm["Diablo.wasm"]
  ld --> fs["src/fs.js"]
  app --> net["webrtc.js / websocket.js"]
```

## Trying it
No command documented: the hosted version is at d07RiV.github.io/diabloweb.

## Cost and gotchas
The full game requires a purchased copy, for example from GoG.
No activity since 2022 and no licence declared.

## What it is not
It is not a distribution of the full game.
It is not the repository of the WebAssembly sources, hosted separately.

## Alternatives
- diasurgical/devilution: the reconstruction project this port derives from.

## For you
Skip: a likeable WebAssembly demonstration, but frozen, unlicensed and unrelated to data.
