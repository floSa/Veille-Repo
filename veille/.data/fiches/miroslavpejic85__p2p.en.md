# miroslavpejic85/p2p

> Peer-to-peer remote desktop and messaging for Windows, via the UDT protocol.

## The problem
Taking control of a remote PC without a paid service.

## What it actually does
Two peers exchange their addresses, connect, then send messages or control the desktop.
WinForms interface, UDT tunnel, AES encryption classes.

## How it is wired
```mermaid
flowchart TD
  F["Form1.cs"] --> U["UdtSharpLib"]
  U --> C["Cryptography"]
  F --> D["StreamingDesktop"]
  D --> S["StreamingLibrary"]
  F --> FN["Functions.cs"]
```

## Trying it
No documented command: compile, run `p2p.exe` as administrator on both PCs and exchange the addresses.

## Cost and gotchas
Free, MIT. Unsigned executable, flagged by antivirus software according to the author, and administrator rights required.

## What it is not
Not a full equivalent of TeamViewer.
Security is neither documented nor audited according to the README.

## Alternatives
No alternative repository named in the README.

## For you
Ignore: a poorly documented, old Windows tool, not to be exposed on a serious network.
