# rasmusab/beepr

> **R package** that plays a notification sound, for those who run long computations.

## The problem
You do not know when a long analysis finishes without watching the screen.

## What it actually does
`beep()` plays one of the built-in sounds or a wav file.
`beep_on_error()` only sounds on error.
`BEEPR_ENABLED=false` mutes the sound.

## How it is wired
```mermaid
flowchart TD
  A["DESCRIPTION"] --> B["NAMESPACE"]
  B --> C["R/beepr.R"]
  C --> D["inst/sounds"]
  E["test-beepr.R"] --> C
  F["man/beep.Rd"] --> C
```

## Trying it
```bash
# dans R, pas dans un shell
install.packages("beepr")
beep("fanfare")
```

## Cost and gotchas
Free. On Linux, you need `paplay`, `aplay` or VLC; playback limited to 15 seconds. License not declared in the catalog.

## What it is not
It is not a remote notification: no sound on a server without a sound card.

## Alternatives
None named in the README.

## For you
Watch it if you work in R locally, since it saves you from monitoring long computations, but it does not help on a server.
