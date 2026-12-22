# mayswind/AriaNg

> **A static web interface for driving the aria2 downloader.**

## The problem
aria2 is driven from the command line or by RPC, which is impractical for following your downloads.

## What it actually does
An AngularJS application in HTML and JavaScript: sorting, search, restart, speed charts, aria2 settings, several RPC hosts, over HTTP or WebSocket.

## How it is wired
```mermaid
flowchart TD
  IDX["src/index.html"] --> RT["router.js"]
  RT --> CT["controllers/list.js"]
  CT --> TK["aria2TaskService.js"]
  TK --> RPC["aria2RpcService.js"]
  RPC --> HT["aria2HttpRpcService.js"]
  RPC --> WS["aria2WebSocketRpcService.js"]
```

## Trying it
```bash
npm install
gulp clean build-bundle
```

## Cost and gotchas
Free. You need an aria2 with RPC; the standard version does not open from the file system, unlike the all-in-one version.

## What it is not
Not a downloader: without aria2, nothing happens.

## Alternatives
None named in the README.

## For you
Handy for monitoring the download of large datasets on a remote server.
