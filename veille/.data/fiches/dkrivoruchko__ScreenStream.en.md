# dkrivoruchko/ScreenStream

> **Android app** that streams screen and audio to a browser or an RTSP client.

## The problem
Showing a phone's screen remotely often requires a cable or a proprietary tool.

## What it actually does
Three modes: local MJPEG without internet, encrypted WebRTC via screenstream.io, RTSP in H.264/H.265.
Capture goes through MediaProjection.
The Play Store version contains ads; F-Droid has none but does not offer WebRTC.

## How it is wired
```mermaid
flowchart TD
  A["app/src"] --> S["screen-capture-engine"]
  A --> C["streaming/core"]
  S --> M["streaming/mjpeg"]
  S --> R["streaming/rtsp"]
  S --> W["streaming/webrtc"]
  W --> WR["webrtc-runtime"]
```

## Trying it
No documented command: install from the Play Store or F-Droid.

## Cost and gotchas
Android 7+.
In MJPEG, the PIN is optional and there is no encryption; mobile data can run out quickly.

## What it is not
It is not a remote control tool: it only streams.

## Alternatives
MediaMTX is not a replacement but the RTSP server needed for client mode.

## For you
Watch it to turn an old phone into an RTSP source for a vision prototype.
