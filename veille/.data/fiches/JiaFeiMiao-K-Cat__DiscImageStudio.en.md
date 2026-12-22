# JiaFeiMiao-K-Cat/DiscImageStudio

> **Software that burns a visible image onto the surface of a CD, DVD or Blu-ray.**

## The problem
Drawing on the face of a disc with an ordinary burner requires computing the data according to the physical geometry.

## What it actually does
Converts an image to ISO, RAW or WAV+CUE for CD, DVD and single-layer BD-R.
Offers preview, calibration from photos and experimental direct burning.
WPF interface on Windows, command line on Linux and macOS.

## How it is wired
```mermaid
flowchart TD
  design["DesignViewModel.cs"] --> cd["CdTrackGenerator.cs"]
  cli["Cli Program.cs"] --> cmd["UnifiedCommandRunner.cs"]
  cmd --> cd
  cmd --> br["BluRayImageMapping.cs"]
  cmd --> burn["WindowsImapiBurner.cs"]
  dvd["SolverEngine.cs"] --> enc["DvdEccBlockEncoder.cs"]
```

## Trying it
```bash
./disc-image-studio --help
./disc-image-studio cd-generate --input picture.png --output sample.wav --sectors 2
```

## Cost and gotchas
Free under GPL-3.0 or later; you need a burner and blank discs you can afford to sacrifice.
Direct burning is Windows only.

## What it is not
Not general-purpose burning software.
The result depends on the disc and the burner; the Linux and macOS CLIs are experimental.

## Alternatives
arduinocelentano CDImage: the original project for images on audio CDs.

## For you
Skip it: a signal processing technical curiosity, with no professional use.
