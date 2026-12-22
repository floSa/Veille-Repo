# qjfoidnh/BaiduPCS-Go

> **Command-line client** for Baidu drive, with Linux-shell-style commands.

## The problem
The official client is poorly suited to scripts and servers.
You want to transfer files from a terminal.

## What it actually does
Lists, downloads in parallel with resume, uploads up to 128 GB and transfers shares.
Handles multiple accounts, an interactive shell and offline downloading.
Upload resume is no longer supported.

## How it is wired
```mermaid
flowchart TD
  M["main.go"] --> S["pcsliner.go"]
  S --> R["runner.go"]
  R --> D["download.go"]
  R --> U["upload.go"]
  D --> API["baidupcs.go"]
  D --> DL["downloader.go"]
  U --> UL["uploader.go"]
```

## Trying it
```bash
BaiduPCS-Go login -cookies=<Cookies>
BaiduPCS-Go ls
BaiduPCS-Go d /我的资源/1.mp4
```

## Cost and gotchas
Login uses cookies or BDUSS, which you must protect. No acceleration for ordinary accounts: too many threads triggers throttling.

## What it is not
Not a way around speed limits.
Depends on Baidu's interfaces, whose changes have already broken features.

## Alternatives
iikira/BaiduPCS-Go: the original project, of which this repo is the extended continuation.

## For you
Skip unless data is delivered to you through Baidu; in that case only hand over the cookies of a secondary account.
