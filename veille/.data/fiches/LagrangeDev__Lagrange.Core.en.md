# LagrangeDev/Lagrange.Core

> **C# implementation of the NTQQ protocol**, for creating bots on the Chinese messaging service QQ.

## The problem
Driving a QQ account by program requires reproducing its protocol.

## What it actually does
`BotContext` drives the internal services, with a homegrown protobuf serialisation.
NuGet package for .NET, C ABI via `Lagrange.Core.NativeAPI` for other languages.
`Lagrange.Milky` exposes a web service usable by bot frameworks such as NoneBot.
The current branch is V2.

## How it is wired
```mermaid
flowchart TD
  milky["Lagrange.Milky"] --> bot["BotContext.cs"]
  native["Lagrange.Core.NativeAPI"] --> bot
  bot --> intern["Lagrange.Core/Internal"]
  bot --> msg["MessageBuilder.cs"]
  intern --> proto["Lagrange.Proto"]
  msg --> codec["Lagrange.Codec"]
```

## Trying it
```bash
# Aucune commande documentée : ajouter le paquet NuGet au projet .NET.
```

## Cost and gotchas
.NET environment and a QQ account. No declared licence.
An unofficial client can lead to the account being suspended; the README places all responsibility on the user.

## What it is not
Not an official Tencent API.
V1 is abandoned and remains on its branch.

## Alternatives
- OpenShamrock: OneBot bot based on Xposed.
- Chronocat: Satori framework based on Electron.

## For you
Skip: no licence, tied to QQ and an unofficial protocol, so no use in a professional data context.
