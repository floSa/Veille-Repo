# aria2/aria2

> **Command-line downloader**, multi-protocol and multi-source, for scripts and servers.

## The problem
A large file downloaded over a single connection is slow and resumes poorly after an interruption.

## What it actually does
Handles HTTP(S), FTP, SFTP, BitTorrent and Metalink, in segments and from multiple sources.
Validates chunks with Metalink checksums.
Runs as a daemon controllable via JSON-RPC or XML-RPC.
Also exists as the `libaria2` library, not built by default.

## How it is wired
```mermaid
flowchart TD
  M["main.cc"] --> E["DownloadEngine.cc"]
  E --> G["RequestGroupMan.cc"]
  G --> H["HTTP / FTP / SFTP"]
  G --> B["BtRuntime.cc"]
  H --> T["SocketCore.cc"]
  E --> R["RpcMethod.cc"]
```

## Trying it
```bash
git clone https://github.com/aria2/aria2.git
autoreconf -i
./configure
make
```

## Cost and gotchas
Free. Building requires a C++11 compiler and several libraries. BitTorrent port forwarding has to be set up yourself.

## What it is not
Not a graphical interface. If the overall checksum fails, it stops without re-downloading. Use the exposed RPC with caution.

## Alternatives
None named in the README.

## For you
Adopt it to pull down large datasets or model weights, with resume and integrity verification.
