# FreeRDP/FreeRDP

> **Free implementation of the RDP protocol, with cross-platform clients, servers and libraries.**

## The problem
Connecting to a remote Windows desktop from Linux or mobile requires speaking Microsoft's RDP protocol.

## What it actually does
`libfreerdp` implements the protocol, `winpr` provides the portable system layer. `channels` modules add audio, clipboard or device redirection. The code contains clients (X11, Wayland, SDL, Android, iOS) as well as a proxy and a « shadow » server.

## How it is wired
```mermaid
flowchart TD
  X11["client/X11 xfreerdp"] --> LIB["libfreerdp"]
  SDL["client/SDL"] --> LIB
  PROXY["server/proxy"] --> LIB
  SHADOW["server/shadow"] --> LIB
  LIB --> WP["winpr"]
  LIB --> CH["channels"]
```

## Trying it
No command documented in the README, which points to the build wiki.

## Cost and gotchas
Free. Building with CMake requires third-party dependencies (OpenSSL, FFmpeg depending on options).

## What it is not
Not a Microsoft product, nor a turnkey remote-control application. It is first a protocol foundation that other software integrates.

## Alternatives
None named in the README.

## For you
Useful for reaching a Windows workstation or server from Linux, but unrelated to data or ML work.
