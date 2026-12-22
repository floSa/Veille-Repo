# eszdman/PhotonCamera

> Android camera with advanced image processing, for users and people curious about computational photography.

## The problem
The manufacturer's camera app leaves little control over processing, and noise reduction varies between models.

## What it actually does
From the code, the app drives capture and applies advanced processing, notably noise reduction and burst alignment. Calibration tools and a list of supported devices come with it. The README only describes the UI libraries used.

## How it is wired
```mermaid
flowchart TD
  SET["settings.gradle"] --> APP["app/src"]
  SET --> CBAR["circularbarlib/src"]
  APP --> CBAR
  APP --> SUP["app/SupportedList.txt"]
  NOISE["tools/noise-blend-calibration"] --> APP
  ALIGN["tools/alignment-bench"] --> APP
```

## Trying it
No documented command in the README.

## Cost and gotchas
Free, GPL-3.0 licence: any derived redistribution must stay under GPL. Compatibility depends on the device.

## What it is not
It is not a reusable image processing library. The README documents neither the algorithms nor the build.

## Alternatives
None named in the README.

## For you
Skip unless curious about burst alignment: the documentation is too thin to get anything out of it without reading all the code.
