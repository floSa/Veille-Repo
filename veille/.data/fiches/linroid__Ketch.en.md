# linroid/Ketch

> **Cross-platform download manager, remotely controllable and embeddable in Kotlin.**

## The problem
Large downloads get cut off, saturate the network and stay tied to the machine that started them.

## What it actually does
Splits into parallel connections, resumes after restart, handles HTTP, FTP, WebDAV, torrents, HLS and DASH.
A server with a REST API can be controlled from other devices, and verifies checksums.
Offers an MCP server and AI agent link discovery in preview.

## How it is wired
```mermaid
flowchart TD
  API["library/api"] --> CORE["library/core"]
  KT["library/ktor"] --> CORE
  TOR["library/torrent"] --> CORE
  CORE --> SRV["library/server"]
  CORE --> SH["app/shared"]
  SRV --> CLI["cli"]
  EXT["browser-extension"] --> SRV
```

## Trying it
```bash
curl -fsSL https://raw.githubusercontent.com/linroid/Ketch/main/install.sh | bash
ketch server
ketch https://example.com/file.zip
```

## Cost and gotchas
Free; AI search uses your own key or a local Ollama model.
Not yet at 1.0; read the script before piping it to `bash`, and protect the token on port 8642.

## What it is not
Not an online service.
Not a data transfer tool for pipelines.

## Alternatives
None named in the README.

## For you
Worth watching: handy for pulling large datasets or models onto a server, but still young.
