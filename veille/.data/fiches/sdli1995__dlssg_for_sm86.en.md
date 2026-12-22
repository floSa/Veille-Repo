# sdli1995/dlssg_for_sm86

> **Proxy DLL** that enables DLSS-G frame generation on RTX 20 and 30 cards.

## The problem
NVIDIA reserves frame generation for recent cards. Owners of RTX 20 and 30 cards don't have access to it.

## What it actually does
A `version.dll` DLL placed next to the game loads a backend, the NVIDIA runtime and recompiled CUDA kernels.
It makes the card appear to the game as a newer architecture.
Offers DLSS-G up to 6X, an optional XeSS-FG engine and INT8 super resolution.
The README publishes measured GPU times per card and resolution.

## How it is wired
```mermaid
flowchart TD
  VD["version.dll proxy"] --> INI["dlssg_sm86.ini"]
  VD --> BK["sm86_backend.dll"]
  BK --> RT["nvngx_dlssg.dll"]
  BK --> KN["fg_kernels.dll"]
  BK --> XE["xefg_kernels.dll"]
  ALT["alternatives dxgi.dll"] --> BK
```

## Trying it
No command documented: copy `version.dll`, `dlssg_sm86.ini` and the `dlssg_sm86\` folder next to the game executable, then enable frame generation.

## Cost and gotchas
Windows x64, D3D12, RTX 20 or 30 card and driver R580 or later. Binary distribution with a self-signed certificate. The README announces GPLv3 for its sources, but the catalogue finds no license, and the package embeds NVIDIA components.

## What it is not
It is not an NVIDIA project nor code auditable here. Offline gains are not in-game frame rate gains. Modifying a game's DLLs can cause problems with online protections.

## Alternatives
No alternative named in a usable way in the README.

## For you
Skip: unauditable binaries injected into games, with uncertain rights; only the write-up on INT8 kernels on tensor cores is of curiosity interest.
