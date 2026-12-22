# electron/electron-quick-start

> **Minimal Electron template**, renamed minimal-repro, for reproducing a bug.

## The problem
A bug buried in a large application is hard to understand and report.

## What it actually does
Provides the bare minimum: `package.json`, `main.js`, `preload.js` and an HTML page.
`main.js` is the main process and creates the window.
The page is the renderer process, `preload.js` runs before it.
You only add the code that shows the problem.

## How it is wired
```mermaid
flowchart TD
  pkg["package.json"] --> main["main.js"]
  main --> pre["preload.js"]
  main --> html["index.html"]
  html --> js["renderer.js"]
  html --> css["styles.css"]
```

## Trying it
```bash
git clone https://github.com/electron/minimal-repro
cd minimal-repro
npm install
npm start
```

## Cost and gotchas
Free, CC0. You need Git and Node.js; the README points to a guide for Linux Bash on Windows.

## What it is not
No longer a starting point for an application: the README points to Electron Forge.
No packaging or automatic updates.

## Alternatives
- Electron Forge: to start a real application.
- Electron Fiddle: to test small experiments without cloning.

## For you
Skip it: an Electron bug report template, outside data and AI.
