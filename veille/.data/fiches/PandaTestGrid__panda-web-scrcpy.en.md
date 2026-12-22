# PandaTestGrid/panda-web-scrcpy

> **Mirror and control an Android phone in Chrome or Edge, over WebUSB.**

## The problem
Driving a phone from a PC requires installing adb and a native client.

## What it actually does
Sends the scrcpy server to the phone over WebUSB and decodes the stream with WebCodecs.
Handles touch, keyboard, mouse, recording and screenshots.
Shares the screen with another browser via PeerJS.
Offers app management, Logcat and an ADB terminal.

## How it is wired
```mermaid
flowchart TD
  dv["DeviceView.vue"] --> ix["Scrcpy/index.ts"]
  ix --> ad["adb-client.ts"]
  ad --> srv["scrcpy-server-v3.3.3"]
  ix --> inp["input.ts"]
  ix --> rec["recorder.ts"]
  dv --> ss["use-screen-share.ts"]
```

## Trying it
```bash
npm install
npm run dev
```

## Cost and gotchas
USB debugging enabled and a Chrome or Edge browser mandatory.
The README states MIT whereas the catalogue indicates Apache-2.0.

## What it is not
The AI, multi-device and performance features belong to the PANDAPERF version, outside this repository.
The latter is said to be free, with no documented open code.

## Alternatives
- scrcpy: native client the project builds on, cited in the acknowledgements.

## For you
Watch: handy for testing a mobile app that embeds a model, but marginal for MLOps.
