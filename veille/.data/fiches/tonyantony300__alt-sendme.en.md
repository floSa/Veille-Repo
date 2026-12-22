# tonyantony300/alt-sendme

> **Encrypted peer-to-peer file transfer** (DashBeam), with no upload to a cloud server.

## The problem
Sending large files through WeTransfer or Drive imposes quotas, accounts and a copy at a third party.

## What it actually does
Built on Iroh: QUIC, TLS 1.3 and blobs verified by BLAKE3, with resume after interruption.
Tickets, links or QR codes, discovery on the local network, paired devices.
Tauri application, CLI, Android and web; self-hostable relays.

## How it is wired
```mermaid
flowchart TD
  UI["Sender.tsx et Receiver.tsx"] --> CMD["commands.rs"]
  CMD --> NODE["node.rs"]
  NODE --> SEND["send.rs"]
  NODE --> RECV["receive.rs"]
  SEND --> PROTO["pairing.rs"]
  WASM["wasm-bridge"] --> NODE
```

## Trying it
No command documented in the README: download an installer or the CLI from the releases.

## Cost and gotchas
Free. About one transfer in ten goes through a relay, for lack of a direct path.
mDNS is often blocked on guest Wi-Fi networks and VPNs.

## What it is not
It is not storage: both devices must communicate.
The web version has limited throughput; the speed figures are the project's own.

## Alternatives
The README compares with Blip, LocalSend, Magic Wormhole and PairDrop, without linking their repositories.

## For you
Worth watching: handy for moving model weights or datasets between machines without going through a cloud.
