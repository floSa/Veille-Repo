# DmytroVasin/DrawPen

> Desktop tool for drawing over the screen during a demo or presentation.

## The problem
Pointing out a precise spot in a screen share with only the mouse is hard to read.

## What it actually does
A global shortcut toggles between drawing and pointer. Pen, shapes, text, highlighter, laser pointer, eraser and whiteboard are accessible from the keyboard. It is an Electron app with drawing, settings and about windows.

## How it is wired
```mermaid
flowchart TD
  MAIN["src/main/index.js"] --> PAGE["app_page/index.js"]
  PAGE --> APP["Application.js"]
  APP --> DESK["DrawDesk.js"]
  APP --> BAR["ToolBar.js"]
  DESK --> FIG["drawer/figures.js"]
  MAIN --> SET["Settings.js"]
  FORGE["forge.config.js"] --> WP["tools/webpack/main.js"]
```

## Trying it
```bash
brew install --cask drawpen
scoop bucket add extras
scoop install extras/drawpen
```

## Cost and gotchas
Free, MIT. On Linux with Wayland, a crash at startup is reported; workaround with `drawpen --ozone-platform=x11`.

## What it is not
It is not a screen capture or recording tool, nor a collaborative whiteboard.

## Alternatives
None named in the README.

## For you
Handy for annotating a notebook or dashboard in a meeting; install only if you give demos often.
