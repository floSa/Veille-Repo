# ClassicOldSong/Apollo

> **Self-hosted desktop streaming server**, a fork of Sunshine, for the Artemis and Moonlight clients.

## The problem
Gaming or working remotely on your PC runs into the host screen resolution, which does not match the client's.
You then need hacks or a dummy display.

## What it actually does
It streams the desktop with AMD, Intel or Nvidia hardware encoding, or software encoding failing that.
On Windows, it creates a virtual display at the client's resolution, with a fixed identity per device.
A web interface handles configuration, pairing and per-client permissions.
It synchronizes the clipboard and runs commands on connection.

## How it is wired
```mermaid
flowchart TD
  client["Artemis/Moonlight Client"] --> http["HTTP/REST API Layer"]
  web["Frontend Web UI"] --> http
  http --> conf["Configuration & Permission Manager"]
  http --> vd["Virtual Display Manager"]
  http --> cap["Capture & Buffer"]
  cap --> enc["Encoder/Decoder Module"]
  vd --> enc
  enc --> net["Network Transport"]
```

## Trying it
```bash
winget install ClassicOldSong.Apollo
choco upgrade apollo -y
```

## Cost and gotchas
A GPU with hardware encoding is advised, on a 5 GHz or wired network. Only the first paired client gets all the permissions.
The virtual display only exists on Windows; other virtual display solutions must be removed. HDR is discouraged by the author.

## What it is not
It is not the original Sunshine: the author announces that compatibility with Sunshine and Moonlight will eventually be lost.
The usage documentation still points to LizardByte's.

## Alternatives
- LizardByte/Sunshine: the original project, if compatibility with standard Moonlight matters more than the additions.

## For you
Skip it: a game streaming tool, useful personally to drive a GPU machine, but with nothing to add to data or MLOps work.
