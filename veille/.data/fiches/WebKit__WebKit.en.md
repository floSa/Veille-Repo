# WebKit/WebKit

> **Cross-platform browser engine**, at the heart of Safari, for developers of browsers and embedded web applications.

## The problem
Displaying the web requires a complete engine; without open code, you can neither integrate it nor fix it.

## What it actually does
Provides the engine used by Safari, Mail and Apple Books.
GTK and WPE ports for Linux, a Windows port to build yourself.
The `Tools/Scripts` scripts build and launch the engine.

## How it is wired
Simplified diagram based on this note, with no diagram provided.
```mermaid
flowchart TD
  SRC["Sources WebKit"] --> BUILD["Tools/Scripts/build-webkit"]
  BUILD --> MAC["Ports Apple"]
  BUILD --> GTK["Port GTK"]
  BUILD --> WPE["Port WPE"]
  MAC --> RUN["Tools/Scripts/run-safari"]
```

## Trying it
```bash
git clone https://github.com/WebKit/WebKit.git WebKit
Tools/Scripts/build-webkit --debug
Tools/Scripts/run-safari --debug
```

## Cost and gotchas
A very large repository and a very heavy build; Xcode and the Metal toolchain required on the Apple side.
Bugs go to Bugzilla, not GitHub. The catalogue finds no global licence.

## What it is not
It is not a ready-to-use browser.
For scraping or testing, an automation tool is better suited than building the engine.

## Alternatives
No alternative named in the README.

## For you
Skip: a data profile consumes a rendering engine through a tool, it does not build it.
