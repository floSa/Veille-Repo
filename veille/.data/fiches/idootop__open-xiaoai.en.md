# idootop/open-xiaoai

> **Reflashing Xiaomi speakers** to connect them to a language model, for tinkerers.

## The problem
Smart speakers lock voice into fixed commands.
You cannot choose the model that answers.

## What it actually does
You patch the firmware to open SSH, then install a Rust client.
The client sends audio, wake word and RPC calls to example servers (xiaozhi, MiGPT, Gemini, stereo).
Only concerns the LX06 and OH2P models.

## How it is wired
```mermaid
flowchart TD
  P["client-patch"] --> F["flash-tool"]
  F --> C["client.rs"]
  C --> A["record.rs"]
  C --> K["kws.rs"]
  C --> R["rpc.rs"]
  R --> X["examples/xiaozhi"]
  R --> G["examples/gemini"]
```

## Trying it
No command documented in this README: follow the linked tutorials (flash, client, then a demo).

## Cost and gotchas
Reflashing can render the speaker unusable, and the project is no longer maintained.
The demos call model services whose bill is yours.

## What it is not
It is not an official Xiaomi product, and other models are not supported.
The README limits use to research and personal testing.

## Alternatives
- idootop/migpt-next: without reflashing.
- yihong0618/xiaogpt: without flashing the hardware.
- hanxi/xiaomusic: for other speakers.

## For you
Skip: discontinued project, tied to two specific models, with hardware risk.
