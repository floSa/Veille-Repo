# LadybirdBrowser/ladybird

> **Independent web browser** with its own engine, in pre-alpha, for developers only.

## The problem
The web relies on very few rendering engines, which concentrates the decisions.

## What it actually does
Multi-process architecture: interface, one isolated rendering process per tab, separate image decoding and networking.
Its own libraries inherited from SerenityOS: web rendering, JavaScript, WebAssembly, TLS, graphics.

## How it is wired
```mermaid
flowchart TD
  ui["Application.cpp"] --> webcontent["WebContent"]
  webcontent --> request["RequestServer"]
  webcontent --> decoder["ImageDecoder"]
  webcontent --> libweb["LibWeb"]
  libweb --> libjs["LibJS"]
  webcontent --> compositor["Compositor"]
```

## Trying it
No command documented in the README: see the build instructions.

## Cost and gotchas
Free under BSD-2-Clause. You have to build it yourself; Linux, macOS or Windows via WSL2.

## What it is not
Not a browser usable day to day, nor an automation or scraping tool.

## Alternatives
No alternative repository named in the README.

## For you
Follow from a distance out of technical interest; nothing to plug into a data project while it is in pre-alpha.
