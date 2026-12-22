# fmz200/wool_scripts

> **Ad blocking rules** and scripts for iOS proxy clients such as Quantumult X or Loon.

## The problem
Mobile applications show ads that system settings do not block.
Writing the rewrite rules yourself is tedious.

## What it actually does
Provides configurations, plugins and rules to import into Loon, Quantumult X, Surge, Shadowrocket, Stash or Egern.
Covers about 538 applications and mini-programs, some rules possibly no longer working.
Also includes scripts for collecting cookies and running tasks.

## How it is wired
```mermaid
flowchart TD
  T["tools/splitRules"] --> L["Loon/plugin"]
  T --> Q["QuantumultX/rewrite"]
  L --> S["Scripts"]
  Q --> S
  SH["Shadowrocket/module"] --> S
  B["boxjs/fmz200_boxjs.json"] --> S
```

## Trying it
No command: you import the URL of a rules file into your proxy client.

## Cost and gotchas
Response rules require MITM: the client decrypts your traffic and runs third-party scripts, including cookie collectors.
The author disclaims all responsibility.

## What it is not
Not a standalone blocker: a compatible iOS proxy client is needed.
Some applications, including most banks, are not covered.

## Alternatives
not documented in the README.

## For you
Ignore it: importing third-party scripts into a proxy that decrypts traffic is a risk unrelated to your job.
