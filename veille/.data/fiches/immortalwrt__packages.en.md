# immortalwrt/packages

> **Feed of package recipes for compiling software on OpenWrt routers.**

## The problem
Compiling software for a router requires suitable recipes and patches.

## What it actually does
Sorts Makefiles and patches by category: network, languages, libraries, multimedia.
Plugs into an OpenWrt buildroot via the feeds scripts.

## How it is wired
```mermaid
flowchart TD
  R["README.md"] --> N["net/"]
  R --> LA["lang/"]
  N --> LI["libs/"]
  LA --> LI
  D["devel/"] --> LA
  MM["multimedia/"] --> LI
```

## Trying it
```bash
./scripts/feeds update packages
./scripts/feeds install -a -p packages
```

## Cost and gotchas
You need an OpenWrt buildroot or the SDK.

## What it is not
Neither a complete system nor a repository of binaries to browse.
The README does not describe what sets this fork apart.

## Alternatives
No alternative repository named in the README.

## For you
Skip: router packaging, off topic unless you have an embedded project.
