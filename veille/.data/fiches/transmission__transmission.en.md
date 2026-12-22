# transmission/transmission

> **BitTorrent client** with desktop interfaces, a server daemon and a web interface.

## The problem
Transferring large files peer to peer requires a stable client, including on a headless server.

## What it actually does
macOS, GTK and Qt interfaces, headless daemon and web control.
`transmission-remote` drives the daemon from the command line.
Tools examine, create and edit `.torrent` files.

## How it is wired
```mermaid
flowchart TD
  WEB["web/src/main.js"] --> RPC["rpc-server.cc"]
  REM["utils/remote.cc"] --> RPC
  DA["daemon.cc"] --> SES["session.cc"]
  SES --> TOR["torrent.cc"]
  TOR --> ANN["announcer.cc"]
  TOR --> PEER["peer-mgr.cc"]
  TOR --> VER["verify.cc"]
```

## Trying it
```bash
git clone --recurse-submodules https://github.com/transmission/transmission Transmission
cd Transmission
cmake -B build -DCMAKE_BUILD_TYPE=RelWithDebInfo
cd build
cmake --build .
sudo cmake --install .
```

## Cost and gotchas
Free. The documentation is announced as outdated and `transmission-cli` is deprecated.

## What it is not
Not a torrent search engine.
Legality depends on the content exchanged.

## Alternatives
No other project named in the README.

## For you
Skip it: except for distributing large datasets via torrent, no connection with your job.
