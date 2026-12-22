# FFmpeg-Builds/FFmpeg-Builds

> **Daily static FFmpeg binaries** for Windows and Linux, with Docker build scripts.

## The problem
Distribution FFmpeg packages are often old or missing certain codecs.

## What it actually does
Publishes builds of the main branch and the release branches every day.
`gpl`, `lgpl`, `nonfree` and shared variants, with options such as `debug` or `lto`.
Each dependency has its own script in `scripts.d`, run in order.

## How it is wired
```mermaid
flowchart TD
  MI["makeimage.sh"] --> BS["build.sh"]
  BS --> VAR["variants/"]
  BS --> ADD["addins/"]
  BS --> RS["util/run_stage.sh"]
  RS --> SC["scripts.d/"]
  SC --> PAT["patches/"]
```

## Trying it
```bash
./makeimage.sh target variant
./build.sh target variant
```
Replace `target` and `variant`, for example `linux64` and `gpl`.

## Cost and gotchas
Free binaries; building requires bash and Docker. Linux: glibc 2.28 minimum.
The `gpl` and `nonfree` variants restrict redistribution, whatever the MIT licence of the scripts.

## What it is not
Not the FFmpeg project itself. Daily builds are only kept for 14 days.
Same README as BtbN/FFmpeg-Builds.

## Alternatives
BtbN/FFmpeg-Builds: same content under the apparent original account, preferable after checking.

## For you
Worth watching rather than depending on: for video preprocessing, first check which address is the reference.
