# ic3w0lf22/Roblox-Account-Manager

> **Windows manager** for multiple Roblox accounts, to switch from one to another.

## The problem
Playing with several accounts forces you to keep logging out and back in.

## What it actually does
It saves the accounts, encrypts their data locally, sorts and groups them.
It lists a game's servers, joins a server and can open several clients if the option is enabled.
It offers a local web API and account control through websocket with a game-side script.

## How it is wired
```mermaid
flowchart TD
  A1["AccountManager.cs"] --> A2["Classes Account"]
  A1 --> A3["Forms"]
  A1 --> A4["Nexus WebsocketServer"]
  A4 --> C2["RAMAccount.lua"]
  A2 --> B1["Resources"]
```

## Trying it
No command: download the archive from the Releases, extract it and run `RBX Alt Manager.exe`.

## Cost and gotchas
Cookies and login links give control of the account: never share them.
Antivirus software flags it, and multi-client may be deemed malicious by Roblox. .NET required.

## What it is not
It is not an official Roblox tool.
It is no longer maintained and does not run on Mac. The claim of no ban risk comes from the author.

## Alternatives
None named in the README.

## For you
Skip, because the repository is archived, handles credentials and has no link to data.
