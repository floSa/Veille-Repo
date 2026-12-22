# localsend/localsend

> **File and message sharing** between nearby devices on the local network, without Internet.

## The problem
Moving a file from a phone to a computer often means going through a cloud, a cable or your own messaging.

## What it actually does
Devices discover each other on the local network then exchange through a REST API over HTTPS, with a certificate generated on each device.
Apps for Windows, macOS, Linux, Android and iOS, plus a command-line client to send files, folders or text.
No third-party server.

## How it is wired
```mermaid
flowchart TD
  cli["cli/main.rs"] --> app["app/mod.rs"]
  app --> discovery["discovery/mod.rs"]
  discovery --> multicast["multicast/mod.rs"]
  app --> send["sending.rs"]
  send --> client["http/client"]
  client --> server["http/server"]
  server --> cert["cert.rs"]
```

## Trying it
```bash
localsend-cli send report.pdf photo.jpg ./project-backup
localsend-cli send --to 192.168.27.26 report.pdf
echo "Hello" | localsend-cli send --to "Cute Tomato" --text -
```

## Cost and gotchas
Free. Open port 53317 (TCP and UDP) inbound and disable access point isolation. No automatic update: prefer a package manager.

## What it is not
It is neither folder synchronisation nor remote sharing: both devices must be on the same network. Empty folders are not sent.

## Alternatives
No alternative repository named in the README.

## For you
Install it: the send command fits into a script to get a result or a model off a local machine without going through the cloud.
