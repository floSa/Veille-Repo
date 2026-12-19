# koush/scrypted

> Home platform and NVR that streams cameras to HomeKit, Google Home and Alexa.

## The problem
Surveillance cameras use a variety of protocols and stream slowly to home assistants.

## What it actually does
A video integration server with smart detections and low-latency streaming, extended through plugins (for example HomeKit). The README provided only points to the installation documentation and explains how to debug plugins in VS Code.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart LR
  CAM["Caméras"] --> SRV["Serveur Scrypted"]
  SRV --> PL["Plugins (ex. plugins/homekit)"]
  PL --> HK["HomeKit, Google Home, Alexa"]
  SDK["Plugin SDK"] --> PL
```

## Trying it
```bash
git clone https://github.com/koush/scrypted
cd scrypted
./npm-install.sh
code plugins/homekit
```

## Cost and gotchas
Free. Installation is described in external documentation, not read here. Node is required for development. A license is present but not identified by GitHub: read it before any commercial use.

## What it is not
It is not a video analysis tool for AI: it is home automation integration. The README says nothing about the detection models used.

## Alternatives
No alternative named in the README.

## For you
Ignore for a data, AI or MLOps profile: it is a home automation product whose README does not document the detection side.
