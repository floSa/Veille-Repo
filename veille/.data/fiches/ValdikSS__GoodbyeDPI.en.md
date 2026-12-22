# ValdikSS/GoodbyeDPI

> **Windows utility** against censorship by packet inspection, for users of filtered networks.

## The problem
Some internet providers block sites by inspecting traffic.
The browser alone can do nothing against these cuts.

## What it actually does
Intercepts packets with the WinDivert driver and modifies them before sending.
Against passive inspection, it blocks redirects and forged responses.
Against active inspection, it fragments TCP packets, alters HTTP headers or sends fake packets.
Can redirect DNS to a resolver on a non-standard port and run as a Windows service.

## How it is wired
```mermaid
flowchart TD
  W["WinDivert"] --> M["goodbyedpi.c"]
  M --> D["dnsredir.c"]
  M --> F["fakepackets.c"]
  M --> H["blackwhitelist.c"]
  M --> T["ttltrack.c"]
  S["service.c"] --> M
```

## Trying it
```bash
goodbyedpi.exe
make CPREFIX=x86_64-w64-mingw32- BIT64=1 WINDIVERTHEADERS=/path/to/windivert/include WINDIVERTLIBS=/path/to/windivert/amd64
```

## Cost and gotchas
Windows 7 to 11 with administrator rights and a kernel driver. The default scripts send DNS to Yandex.
Check that local law allows circumvention.

## What it is not
Not a VPN: neither encryption nor anonymity.
Not effective everywhere, and adding spaces to requests can break some sites.

## Alternatives
- zapret: also covers macOS and Linux.
- PowerTunnel: cross-platform, with an Android version.
- ByeDPI: works on Android without root.

## For you
Skip: a networking tool for Windows, unrelated to a data or MLOps workflow.
