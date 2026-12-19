# alejandrobujan/tendedero

> macOS app that hangs recent screenshots and copies on a hidden line at the top of the screen.

## The problem
Screenshots pile up on the Desktop and the clipboard has no visible history.

## What it actually does
A line appears when the pointer rests in the middle of the menu bar. There you find screenshots, screen recordings, copied text (as Markdown notes) and links. Click to copy, drag to an app or folder, annotate in Markup, search by text read from images (local recognition), pinning. No network access, no account, no usage analytics according to the README.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart TD
  A[AppDelegate] --> B[LinePanel et LineView]
  A --> C[ScreenshotWatcher]
  A --> D[ClipboardWatcher]
  C --> E[Line]
  D --> E
  E --> F[SearchIndex local]
```

## Trying it
```bash
brew install tendedero
git clone git@github.com:alejandrobujan/tendedero.git
cd tendedero
scripts/build-app.sh
open build/Tendedero.app
```

## Cost and gotchas
Free. macOS 14+, Swift toolchain to build. It takes over the screenshot setting and restores it on quit. The README says MIT for the code (name and icon excluded), while GitHub does not recognize the license.

## What it is not
Not a synced clipboard manager: it ignores password fields and the universal clipboard. Nothing is shared between machines.

## Alternatives
No alternative cited in the README.

## For you
Ignore: a macOS comfort utility unrelated to data / AI / MLOps, and the license needs checking before reusing the code.
