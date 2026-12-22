# Script-Hub-Org/Script-Hub

> Converter of rules and modules between proxy apps (Surge, Loon, Stash, Quantumult X).

## The problem
Each proxy app has its own rewrite and script format. A module written for one does not work in another.

## What it actually does
It parses rewrites, modules, plugins, rule sets and scripts, then produces the target format. It lets you modify the arguments of a remote module without copying it locally. A web interface offers direct import. A server deployment without a proxy app is being tested.

## How it is wired
```mermaid
flowchart TD
  IX["index.js"] --> SV["service.js"]
  SV --> SH["script-hub.js"]
  SH --> RP["Rewrite-Parser.js"]
  SH --> RL["rule-parser.js"]
  SH --> SC["script-converter.js"]
  RP --> EN["env/env.js"]
```

## Trying it
Installation is described in the external documentation. The only command in the README:
```bash
pnpm preview
```

## Cost and gotchas
Free, but it assumes a compatible proxy app, sometimes paid. Converted scripts come from third parties: read them before running them.

## What it is not
It is neither a proxy nor a VPN. Compatibility of converted scripts is not guaranteed.

## Alternatives
None named in the README.

## For you
Skip: a utility for mobile proxy hobbyists, with no use in data or MLOps.
