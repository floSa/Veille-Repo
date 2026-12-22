# andreknieriem/headunit-revived

> **Android application** that turns a tablet or phone into an Android Auto receiver.

## The problem
Vehicles or car stereos without Android Auto cannot display the phone's projection.

## What it actually does
USB or wireless connection: dongle, native mode, headunit server or Wireless Helper.
The main code is in `app/src`, shared interfaces in `contract`.
Handles vehicle buttons, night mode and several quirks of FYT head units.
Connection can be triggered by `headunit://` intent.

## How it is wired
```mermaid
flowchart TD
  root["settings.gradle.kts"] --> appb["app/build.gradle.kts"]
  root --> cb["contract/build.gradle.kts"]
  appb --> src["app/src"]
  src --> csrc["contract/src"]
  cb --> csrc
  second["tools/second-screen"] --> src
```

## Trying it
```bash
adb shell am start -a android.intent.action.VIEW -d "headunit://connect?ip=192.168.1.25"
```

## Cost and gotchas
Android Auto 17.4 and later may block classic wireless; the workaround requires root on the phone.
Some options require Shizuku, and h265 decoding is faulty on some devices.

## What it is not
Not a Google product, nor guaranteed to last: every Android Auto update may break a mode.
Version 4.0.0 is still in alpha.

## Alternatives
- mikereidis/headunit: the original project, which this one revives.

## For you
Skip for work: a car tool, unrelated to data or AI.
