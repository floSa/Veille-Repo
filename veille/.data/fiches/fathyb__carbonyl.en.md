# fathyb/carbonyl

> **Chromium browser** displayed in a terminal, for people working in a console or over SSH.

## The problem
Text browsers handle neither JavaScript nor video. On a machine with no graphics server, viewing a modern page is hard.

## What it actually does
A Rust library handles keyboard, mouse and rendering as xterm sequences, connected to a patched Chromium and Skia. It supports most web APIs, including WebGL, WebGPU, audio and video.

## How it is wired
```mermaid
flowchart TD
  CLI["src/cli/program.rs"] --> LIB["src/lib.rs"]
  IN["src/input/parser.rs"] --> BR["src/browser bridge"]
  LIB --> BR
  BR --> RS["render_service_impl.cc"]
  RS --> OUT["output/renderer.rs"]
  OUT --> XT["output/xterm.rs"]
  PS["scripts/patches.sh"] --> PT["patches/chromium"]
```

## Trying it
```bash
docker run --rm -ti fathyb/carbonyl https://youtube.com
npm install --global carbonyl
carbonyl https://github.com
```

## Cost and gotchas
Free. On Linux without Docker, you need Chromium's dependencies. Building takes about 100 GB of disk and an hour on a big machine. No commit since July 2024: the embedded Chromium is ageing.

## What it is not
No full screen and no extensions. Do not use it to browse sensitive sites without security updates.

## Alternatives
- Lynx: better text rendering, without JavaScript.
- Browsh: built on Firefox, handles extensions, heavier on resources.

## For you
Watch it for viewing a web interface on a server over SSH, but the frozen repository rules out depending on it.
