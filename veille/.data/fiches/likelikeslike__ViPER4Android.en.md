# likelikeslike/ViPER4Android

> **Material 3 interface** for the ViPER4Android audio effects engine on rooted Android.

## The problem
The ViPER4Android FX engine needs an interface to tune its effects. Different settings must also be kept for each headset or speaker.

## What it actually does
The app drives equalisers, compressors, convolution and spatialisation, globally or per app. It remembers one profile per audio device. A script converts old presets to the v2.1 JSON format.

## How it is wired
```mermaid
flowchart TD
  make["Makefile"] --> gradle["build.gradle.kts"]
  gradle --> app["app/build.gradle.kts"]
  app --> src["app/src : interface et DSP"]
  res["app/res-template"] --> src
  conv["tools/convert_preset.py"] --> src
```

## Trying it
```bash
python3 tools/convert_preset.py preset.json --to 2.1 -o preset.v2.json
```

## Cost and gotchas
The ViPERFX_RE Magisk module must be flashed, so a rooted device is needed. Per-app mode requires root or installation as a system app.

## What it is not
Installing the APK does not give you a standalone audio engine: without the driver, effects are not applied.

## Alternatives
None named in the README.

## For you
Skip it: audio tuning for rooted phones, unrelated to data, and rooting weakens a work device.
