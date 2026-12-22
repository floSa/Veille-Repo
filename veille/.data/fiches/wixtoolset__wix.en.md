# wixtoolset/wix

> A **toolset** that compiles XML descriptions into Windows installers, for developers.

## The problem
Creating a reliable Windows installer by hand is complex.
You need a reproducible declarative format.

## What it actually does
The `wix` command line compiles XML sources according to schemas.
It relies on shared libraries and loads extensions.
This repository contains the code of the tool itself.

## How it is wired
```mermaid
flowchart TD
  DEV["devbuild.cmd"] --> PROPS["src/Directory.Build.props"]
  PROPS --> WIX["src/wix"]
  XSD["src/xsd"] --> WIX
  API["src/api"] --> WIX
  LIBS["src/libs"] --> API
  WIX --> EXT["src/ext"]
```

## Trying it
```bash
git clone https://github.com/yourdomain/wix.git
devbuild
build\wix\Debug\publish\wix\wix --help
```

## Cost and gotchas
A maintenance fee is required if the project helps you generate revenue, including to download releases. Building requires Windows, Visual Studio 2026 and many components.

## What it is not
Not a cross-platform tool or a package manager.
Commercial use is not simply free.

## Alternatives
None cited in the README.

## For you
Skip for a data or MLOps profile, since it is only used to package Windows software.
