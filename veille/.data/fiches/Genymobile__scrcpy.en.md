# Genymobile/scrcpy

> **Display and control** of an Android device from a computer, over USB or TCP/IP.

## The problem
Testing or demonstrating an application on a phone means handling the device and capturing the screen by roundabout means.

## What it actually does
It pushes a server to the device, encodes screen and audio, then decodes and displays them on the computer.
Keyboard, mouse and gamepad are sent back to Android; recording, virtual display, camera and V4L2 webcam (Linux) are possible.
No root and no installed application.

## How it is wired
```mermaid
flowchart TD
  cli["cli.c"] --> client["scrcpy.c"]
  client --> adb["adb.c"]
  client --> launch["server.c"]
  launch --> server["Server.java"]
  server --> decoder["decoder.c"]
  decoder --> screen["screen.c"]
  input["input_manager.c"] --> server
```

## Trying it
```bash
scrcpy --video-codec=h265 --max-size=1920 --max-fps=60 --no-audio --keyboard=uhid
scrcpy --video-source=camera --video-codec=h265 --camera-size=1920x1080 --record=file.mp4
scrcpy --otg
```

## Cost and gotchas
Free, no account. Android 5.0 minimum, USB debugging enabled (except in OTG mode), audio from Android 11; Xiaomi devices require an extra security option.

## What it is not
No iOS mirroring, not an automated testing tool. The repository warns to download only from the official source.

## Alternatives
No alternative repository named in the README.

## For you
Handy for filming a demo of an on-device model on Android; outside that case, it plays no part in data work.
