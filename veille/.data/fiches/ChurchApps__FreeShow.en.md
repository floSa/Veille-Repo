# ChurchApps/FreeShow

> **Free presentation software** for projecting text and media, designed for churches.

## The problem
Venue projection software is expensive or complicated.

## What it actually does
An Electron and Svelte app for creating slideshows and projecting them.
It offers a stage display, browser remote control and media, with NDI, MIDI and OSC according to the code.
Embedded web servers serve the remote views.

## How it is wired
```mermaid
flowchart TD
  ui["src/frontend"] --> pre["preload.ts"]
  pre --> main["electron/index.ts"]
  main --> data["electron/data"]
  main --> out["electron/output"]
  main --> ndi["electron/ndi"]
  main --> srv["servers.ts"]
  srv --> stage["server/stage"]
```

## Trying it
```bash
npm install
npm start
```

## Cost and gotchas
Free. Building requires Node.js, Python 3.12 with setuptools, and Visual Studio on Windows or `libfontconfig1-dev` on Linux.

## What it is not
It is not a slide generator for reports.

## Alternatives
No alternative named in the README.

## For you
Skip it: a projection control room tool, with no use for data or AI.
