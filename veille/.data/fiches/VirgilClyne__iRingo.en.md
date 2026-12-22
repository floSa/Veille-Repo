# VirgilClyne/iRingo

> **Network rewrite modules to unlock Apple services**, on iOS, macOS and watchOS.

## The problem
Some Apple features (weather, maps, Siri, TV) are limited by region or version.

## What it actually does
Independent modules for Loon, Surge, Stash and other clients, based on rewriting, scripts and MitM.
Configuration panel via BoxJs.
This repository only contains the home page: the code lives in external repositories referenced by `.gitmodules`.

## How it is wired
Simplified diagram based on this note, with no internal code visible.
```mermaid
flowchart TD
  RD["README.md"] --> GM[".gitmodules"]
  GM --> MOD["Depots de modules"]
  MOD --> CLI["Loon, Surge, Stash"]
  BOX["BoxJs"] --> MOD
```

## Trying it
No command documented in the README.

## Cost and gotchas
You need a compatible proxy client, some paid, and to enable MitM: the targeted HTTPS traffic is then decrypted on the device.
Shadowrocket support is partial.

## What it is not
It is not standalone software nor an Apple product.
A system update can break a module; the old video tutorials are outdated.

## Alternatives
No alternative named in the README.

## For you
Skip: Apple device customisation with traffic interception, unrelated to a data job.
