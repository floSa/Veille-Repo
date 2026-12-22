# BtbN/FFmpeg-Builds

> **Automated static FFmpeg builds** for Windows and Linux, x86_64 and arm64.

## The problem
Getting a recent, full-featured FFmpeg without compiling it yourself with all its dependencies is painful.

## What it actually does
Publishes daily builds; the end-of-month one is kept for two years and `latest` has a stable URL.
A compilation in Docker containers assembles each dependency from `scripts.d`.
Variants control license and linking, static or shared.

## How it is wired
```mermaid
flowchart TD
  B["build.sh"] --> M["makeimage.sh"]
  M --> IMG["images/base"]
  B --> V["variants/"]
  V --> S["scripts.d/"]
  S --> P["patches/"]
  CI[".github/workflows/build.yml"] --> B
```

## Trying it
```bash
./makeimage.sh target variant
./build.sh target variant
```

## Cost and gotchas
Free; to build it yourself: bash and Docker. Linux from glibc 2.28.
`gpl` and `nonfree` restrict redistribution; `lto` is highly experimental.

## What it is not
Not FFmpeg itself, and no automatic 32-bit or macOS builds are announced.

## Alternatives
No alternative named in the README.

## For you
Adopt it to pin a recent FFmpeg in audio or video pipelines, locking to a monthly build.
