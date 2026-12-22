# webrtc/samples

> **JavaScript examples** of the WebRTC APIs, for real-time web developers.

## The problem
The WebRTC APIs are hard to get to grips with without running examples.

## What it actually does
Each example has its folder with page, style and script: camera and screen capture, peer-to-peer connection, data channels, insertable streams.
Webdriver tests verify them.
All can be viewed online.

## How it is wired
```mermaid
flowchart TD
  IDX["index.html"] --> GUM["getusermedia/gum"]
  IDX --> PC1["peerconnection/pc1"]
  IDX --> DC["datachannel/basic"]
  GUM --> PC1
  PC1 --> INS["insertable-streams"]
  WD["test/webdriver.js"] --> PC1
```

## Trying it
```bash
npm install && npm start
```

## Cost and gotchas
Free. Node for running locally; the pages ask for access to the camera or microphone. Browser API bugs are reported elsewhere.

## What it is not
Not a library or a ready-to-use signalling server.

## Alternatives
None named in the README.

## For you
Worth watching: a useful reference for a real-time voice or video assistant in the browser.
