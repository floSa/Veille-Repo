# ProxymanApp/TCPViewer

> Native macOS packet analyzer, for developers who debug the network with a clear interface.

## The problem
Wireshark is rich but not very native on Mac. Finding which application or domain emits a packet takes work.

## What it actually does
Captures via `libpcap` and dissects with the Wireshark libraries; opens and exports PCAP and PCAPNG files.
Groups by application, domain or IP, and follows TCP and UDP streams.
A `tcpviewer-cli` CLI and an MCP server automate the application; MCP is reserved for the PRO version.

## How it is wired
```mermaid
flowchart TD
  NI["Features/NetworkInspector"] --> LIVE["LiveCapture NativeLiveCaptureSession"]
  LIVE --> DIS["Dissection WiresharkEpanSession"]
  DIS --> MOD["Models PacketModels"]
  LIVE --> HELP["TCPViewerHelperTool"]
  CLI["tcpviewer-cli"] --> MCP["Features/MCP"]
  MCPB["tcpviewer-mcp"] --> MCP
  MCP --> NI
```

## Trying it
```bash
brew install cmake ninja meson pkg-config autoconf automake libtool
git submodule update --init --recursive
./scripts/bootstrap-wireshark.sh
xcodebuild -project TCPViewer.xcodeproj -scheme TCPViewer build
```

## Cost and gotchas
Apple Silicon Mac on macOS 15 or later; compiling requires Xcode 16 and building Wireshark from source. The MCP feature is paid (PRO); the README states GPL-2.0-or-later, to be confirmed.

## What it is not
It is not an HTTPS proxy: nothing indicates TLS decryption. It runs on neither Linux nor Windows.

## Alternatives
No alternative repository named in the README (Wireshark is cited as a reference).

## For you
Keep an eye on it if you debug network calls from agents or services on a Mac, but the paid MCP limits its interest for automation.
