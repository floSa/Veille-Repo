# msasanmh/DNSveil

> **Encrypted DNS client for Windows** with a local proxy against SNI or DNS blocking.

## The problem
Plaintext DNS can be read and filtered, and some networks block sites by DNS or SNI.

## What it actually does
Tests DoH, DoT and DNSCrypt servers, then applies the fastest one to the network card.
Serves a local DNS and proxy with fragmentation or fake SNI.
Per-domain rules in a text file.

## How it is wired
```mermaid
flowchart TD
  UI["DNSveil MainWindow"] --> SC["ScanDns.cs"]
  UI --> NIC["SetDnsOnNic.cs"]
  SC --> DOH["DoHClient.cs"]
  SRV["MsmhAgnosticServer.cs"] --> DOH
  SRV --> PT["ProxyTunnel.cs"]
  PT --> FR["Fragment.cs"]
```

## Trying it
No documented command: install the two .NET 6 runtimes then download the latest version.

## Cost and gotchas
.NET 6 is no longer maintained. The SSL decryption option installs a self-signed root certificate.
Antivirus software flags WinDivert.

## What it is not
It is not a VPN: your IP address remains visible.
It is not cross-platform.

## Alternatives
None cited in the README.

## For you
Ignore, because installing a root certificate for consumer networking brings nothing to data work.
