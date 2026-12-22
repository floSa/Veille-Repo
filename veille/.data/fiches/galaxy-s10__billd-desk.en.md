# galaxy-s10/billd-desk

> **WebRTC remote desktop for Windows, macOS, Android and browser, in Chinese.**

## The problem
Remote control tools limit duration, frames per second or number of channels without a subscription.
Driving several machines quickly gets expensive.

## What it actually does
Controls a computer or an Android device from the web, desktop or a phone, with H264/H265/AV1 hardware encoding.
File transfer, clipboard, wake-on-LAN and custom relay server.
This repository is the open client, in Vue and Electron; the Pro version is closed.

## How it is wired
```mermaid
flowchart TD
  EM["electron-main/index.ts"] --> RM["views/remote/index.vue"]
  RM --> RD["webrtc/remoteDesk.ts"]
  RD --> WRT["network/webRTC.ts"]
  RD --> WS["use-websocket.ts"]
  RM --> API["api/deskUser.ts"]
  API --> REQ["utils/request.ts"]
```

## Trying it
No command documented in the README: download a client from desk.hsslive.cn or try the web version.

## Cost and gotchas
Privacy screen, virtual screen, screen wall and high quality are paid; the Pro code is for sale.
The default service is the author's: check who relays your sessions.

## What it is not
The README's feature list mostly describes the Pro version, which is not open.
The comparison shows that the open version has neither unattended access nor controlled Android; Linux and iOS not supported.

## Alternatives
No repository cited with a full name; RustDesk is mentioned among the tools the author tried.

## For you
Keep an eye on it and no more: it is not suited to reaching a Linux GPU machine.
