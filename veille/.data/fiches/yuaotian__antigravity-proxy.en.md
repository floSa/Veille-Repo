# yuaotian/antigravity-proxy

> **Windows DLL patch** that routes Antigravity traffic through a chosen proxy.

## The problem
Antigravity does not easily follow a proxy without TUN mode, which diverts all of the machine's traffic.

## What it actually does
A `version.dll` placed in the installation folder hooks sockets (MinHook) to a SOCKS5 or HTTP proxy, for Antigravity processes only.
An IDE extension shows the status, edits `config.json` and reapplies the patch after updates.
PowerShell scripts install and diagnose.

## How it is wired
```mermaid
flowchart TD
  O1["install-online.ps1"] --> D3["VersionProxy.cpp"]
  D3 --> D1["src/main.cpp"]
  D1 --> D2["Hooks.cpp"]
  D2 --> D4["Socks5.hpp"]
  D2 --> D5["FakeIP.hpp"]
  E1["extension.js"] --> E3["patchGuard.js"]
```

## Trying it
```bash
.\build.ps1
```
Building requires Visual Studio 2022 and CMake; the proposed online install downloads a script through a third-party mirror.

## Cost and gotchas
You need your own proxy. Injecting a DLL may trigger antivirus software, and use may violate the service's terms.
Running a remote script fetched through a mirror is risky.

## What it is not
Not a VPN or a proxy provider. Does not work under WSL.
The `pseudocode_dll/` folder contains decompiled third-party code, separate from the build.

## Alternatives
None named in the README.

## For you
Skip it: a Windows injection patch tied to a single vendor, with an unjustified security risk.
