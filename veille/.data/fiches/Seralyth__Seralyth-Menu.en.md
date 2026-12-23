# Seralyth/Seralyth-Menu

> **Community mod menu** for the game Gorilla Tag, aimed at players and modders.

## The problem
According to the README, the Gorilla Tag modding scene has closed itself behind paywalls and obfuscated code.
This menu offers an open-source version.

## What it actually does
A `.dll` plugin for Gorilla Tag, from a fork of ii's Stupid Menu, which gathers more than a thousand mods according to the project.
It contacts Seralyth servers for telemetry, administration, text-to-speech and the friends system.
An AI assistant mod, to be enabled, sends requests to text.pollinations.ai.
Compatibility is documented for Windows, macOS and Linux; videos do not work on macOS or Linux.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart LR
  SRC["Code source et Directory.Build.props"] --> DLL["Seralyth-Menu.dll"]
  DLL --> PLG["Dossier plugins"]
  PLG --> JEU["Gorilla Tag"]
  JEU --> SRV["menu.seralyth.software"]
  JEU --> IA["text.pollinations.ai"]
```

## Trying it
No documented command. The README says to download the latest version, drop `Seralyth-Menu.dll` into the plugins folder, then launch Gorilla Tag. From source: adjust `Directory.Build.props` then build with `Ctrl + Shift + B`.

## Cost and gotchas
Free, with donations possible; you must own the game and have a plugins folder.
The menu sends data to third-party servers, including for administrative use: read the privacy policy. The repository is archived.

## What it is not
It is not a product affiliated with Gorilla Tag or Another Axiom, nor endorsed by them.
The Seralyth names, logos and visuals are not covered by the GPL-3.0 license.
The README says nothing about the risks of sanctions in online play.

## Alternatives
No alternative offered; the README only cites ii's Stupid Menu as the original project.

## For you
Skip: it is a game mod menu, archived and chatty on the network, of no value for data, AI or MLOps work.
