# moonlight-stream/moonlight-android

> **Android client for streaming games from a PC running Sunshine or GameStream.**

## The problem
Playing games installed on your PC from your phone requires a low-latency stream.

## What it actually does
Discovers and pairs the host, then receives the video and audio stream.
Decodes with MediaCodec and sends back touch or gamepad input.
Works locally or over the Internet, with a native C core.

## How it is wired
```mermaid
flowchart TD
  view["AppView"] --> pair["PairingManager"]
  pair --> http["NvHTTP"]
  view --> conn["NvConnection"]
  conn --> bridge["MoonBridge"]
  bridge --> core["moonlight-core"]
  conn --> video["MediaCodecDecoderRenderer"]
```

## Trying it
```bash
git submodule update --init --recursive
```
Then compile with Android Studio or Gradle; binaries are on the app stores and F-Droid.

## Cost and gotchas
Free under GPL-3.0. You need a host PC; compiling requires the NDK.

## What it is not
Not the server: only the client.

## Alternatives
No alternative named in the README.

## For you
Ignore: personal leisure, unrelated to data work.
