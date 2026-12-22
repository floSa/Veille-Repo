# egametang/ET

> **C# client and server framework for Unity online games**, with tooling for coding agents.

## The problem
An MMO requires distributed servers, hot reload and end-to-end tests that are hard to assemble.

## What it actually does
Actors on fibers, shared client and server code, hot reload, tests with bots.
Analyzers enforce the architecture rules and a Unity bridge lets an AI drive the editor.
Split into `cn.etetet.*` packages.

## How it is wired
```mermaid
flowchart TD
  MAN["Packages/manifest.json"] --> ST["cn.etetet.statesync"]
  MAN --> UB["cn.etetet.unitybridge"]
  MAN --> YF["cn.etetet.yiuiframework"]
  SC["Scripts/Publish.ps1"] --> MAN
  CL["CLAUDE.md"] --> UB
```

## Trying it
```bash
./Run.sh Config/StartConfig/192.168.12.188.txt
```

## Cost and gotchas
ET license: learning only, paid commercial use (4999), some packages sold separately.
.NET and Unity required; documentation mostly in Chinese.

## What it is not
It is not reusable free software.
The performance and commercial successes cited are the project's own claims.

## Alternatives
No alternative named in the README.

## For you
Skip it: online games under a restrictive license; only the idea of constraining agents with analyzers is worth a glance.
