# bk138/droidVNC-NG

> **VNC server** for Android without root, for controlling a device remotely.

## The problem
Controlling a phone or tablet remotely often requires root access or a third-party service.

## What it actually does
Shares the screen and accepts mouse and keyboard via the accessibility service, on Android 7 or later.
Built-in noVNC web client, reverse connection, repeater, file transfer, automatic startup.
Controllable by Intents and preconfigurable by JSON file or MDM.

## How it is wired
```mermaid
flowchart TD
  BG["build.gradle"] --> AB["app/build.gradle"]
  AB --> AS["app/src"]
  JPG["libjpeg-turbo"] --> VNC["libvncserver"]
  VNC --> AS
  NOVNC["noVNC"] --> AS
  INT["Intent-Interface.md"] --> AS
```

## Trying it
```bash
git submodule update --init
adb shell cmd appops set net.christianbeier.droidvnc_ng PROJECT_MEDIA allow
```
Usual installation: F-Droid or Google Play.

## Cost and gotchas
Free, GPL-2.0. From the Internet, only the password exchange is encrypted: go through a VPN.
Since Android 10, the capture permission is asked again at every startup.

## What it is not
Not end-to-end encrypted remote access. No secondary screens; some Android 16 applications ignore input.

## Alternatives
- oNaiPs/droid-VNC-server: the cited ancestor, only to understand the origin.

## For you
Keep it for automating or demoing a mobile application on a test device, within a trusted network.
