# Facepunch/Facepunch.Steamworks

> **C# wrapper for the Steamworks SDK** for Unity or .NET game developers.

## The problem
Existing C# Steamworks bindings expose raw functions, require a third-party DLL or carry restrictive licences.

## What it actually does
Offers an object-oriented API: friends, achievements, servers, voice, authentication, Workshop, Steam Cloud, inventory.
Asynchronous calls and C# events, client and server side, on Windows, Linux and MacOS.
A generator reads `steam_api.json` to produce the interfaces.

## How it is wired
```mermaid
flowchart TD
  SDK["steam_api.json"] --> PR["Generator/Program.cs"]
  PR --> GI["Generated/Interfaces"]
  CL["SteamClient.cs"] --> WR["SteamFriends.cs SteamUgc.cs"]
  SV["SteamServer.cs"] --> WR
  WR --> GI
  GI --> SI["Classes/SteamInternal.cs"]
  SI --> DLL["steam_api64.dll"]
```

## Trying it
No documented command. The README shows initialisation in C#: `SteamClient.Init( 4000 );`, with your game's appid.

## Cost and gotchas
A running Steam client and an appid are required, otherwise initialisation throws an exception. .NET project, unrelated to Python.

## What it is not
Not the Steam SDK: Valve's native DLL is still needed. No use outside a game or application distributed through Steam.

## Alternatives
None named in the README.

## For you
Skip for a data or AI profile: it is game platform integration, unrelated to your work.
