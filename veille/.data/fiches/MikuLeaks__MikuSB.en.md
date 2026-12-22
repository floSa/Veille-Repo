# MikuLeaks/MikuSB

> **Local server emulator for a dungeon video game, for research and testing.**

## The problem
Studying the behavior of an online game client without a server of your own is impossible. This project provides a local substitute.

## What it actually does
A .NET application starts an HTTP distribution server, a TCP game server and an optional local proxy on `127.0.0.1:8888`.
Login, inventory, characters, weapons and entry into some stages are handled.
Full combat, missions, gacha and multiplayer are not.

## How it is wired
```mermaid
flowchart TD
  PX["Proxy/ProxyServer.cs"] --> SS["SdkServer.cs"]
  LIS["Server/Listener.cs"] --> TCP["TcpSharp/SocketListener.cs"]
  TCP --> HM["Server/Packet/HandlerManager.cs"]
  HM --> CGS["Server/CallGS/CallGSRouter.cs"]
  CGS --> PI["Game/Player/PlayerInstance.cs"]
  PI --> DBH["Common/Database/DatabaseHelper.cs"]
```

## Trying it
```bash
dotnet build
```
You then need to set `GamePath` in `Config.json`, start the server, then run the `game` command.

## Cost and gotchas
Free, with the .NET 10 SDK (the README announces a `net9.0` application). The game and its data are not provided.

## What it is not
It is not a way to access the official services or to exploit them commercially, the README rules that out. The game loop is incomplete. The game's rights remain with their owners.

## Alternatives
No alternative named in the README.

## For you
Skip it, as game server emulation brings nothing to data or AI work and raises a rights question.
