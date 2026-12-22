# ja7ad/hydra

> **Multi-source download manager** in Rust, with a command line and a graphical interface.

## The problem
A download over a single connection stays slow and stalls on a lazy server.
Large files require resuming and integrity checking.

## What it actually does
It splits files into ranges spread over several connections and mirrors, and reassigns the work of slow sources.
The CLI accepts wget and curl options, and handles HTTP, FTP, SOCKS and CONNECT.
Wasm or native plugins add sources (YouTube, torrent), and browser extensions hand downloads over to it.

## How it is wired
```mermaid
flowchart TD
  cli["hydra-cli/src/main.rs"] --> sched["hydra-core/src/sched.rs"]
  gui["hydra-gui/src/main.rs"] --> sched
  sched --> transfer["hydra-net/src/transfer.rs"]
  ext["extensions/chrome/background.js"] --> host["hydra-host/src/main.rs"]
  host --> gui
  cli --> mgr["hydra-plugin/src/manager.rs"]
  mgr --> yt["hydra-youtube/src/lib.rs"]
```

## Trying it
```bash
curl -fsSL https://raw.githubusercontent.com/ja7ad/hydra/main/install.sh | bash -s -- --cli
brew install ja7ad/tap/hydra
hydra https://example.com/archive.tar.gz
```

## Cost and gotchas
Native plugins run outside a sandbox with Hydra's permissions. On Ubuntu, `apt install hydra` installs a different piece of software: the package is `hydra-download-manager`.
macOS application not notarized. Project created in August 2026, so young.

## What it is not
The speed measurements are the author's, on their own machine.
The static musl CLI version does not load native plugins.

## Alternatives
No alternative repository named in the README apart from aria2c, wget and curl cited for comparison.

## For you
Worth trying to fetch large datasets with a checksum, but wait for it to mature before automating it.
