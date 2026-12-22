# bannedbook/fanqiang

> **Tutorials in Chinese for bypassing Internet censorship, organised by platform.**

## The problem
In censored countries, finding an up-to-date method for each device is difficult.
Scattered guides quickly become obsolete.

## What it actually does
The README serves as an index to Windows, macOS, iOS, Android, router and console guides.
It also points to ready-to-use packages bundling free servers, and to an Android news application.
Some guides cover setting up your own server.

## How it is wired
```mermaid
flowchart TD
  R["README.md"] --> G["guides par plateforme"]
  R --> A["fqnews2/app"]
  A --> L["fqnews2/libcore"]
  R --> S["v2ss/server-cfg"]
  R --> B["ChromeGo et EdgeGo"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
The free-server packages are third-party binaries: a real risk to privacy and security.
Circumvention may be illegal depending on the country. The README asks that no commercial use be made.

## What it is not
Not audited software nor a guaranteed service: results vary by network.
No license is declared.

## Alternatives
No alternative repository named in the README.

## For you
Skip: a topic outside data and MLOps, and running binaries with unknown servers on a work machine is not reasonable.
