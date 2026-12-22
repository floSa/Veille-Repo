# termux/termux-packages

> **Build recipes** for the packages of Termux, the Linux environment on Android.

## The problem
Linux software does not compile as is for Android.

## What it actually does
Each package has a `build.sh` and patches, sorted by type.
`build-package.sh`, in the provided Docker image, compiles the recipe with the NDK patches.
`build-all.sh` chains the packages.

## How it is wired
```mermaid
flowchart TD
  BA["build-all.sh"] --> BP["build-package.sh"]
  DK["scripts/Dockerfile"] --> BP
  NDK["ndk-patches"] --> BP
  BP --> PK["packages"]
  BP --> X["x11-packages"]
  BP --> RT["root-packages"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free. Building takes time and disk space; license to be checked, each package having its own.

## What it is not
Not the Termux application itself.
Not needed to simply install packages.

## Alternatives
No alternative named in the README.

## For you
Skip it, since it is only used for packaging for Android, outside your data and MLOps uses.
