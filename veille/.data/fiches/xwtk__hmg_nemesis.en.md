# xwtk/hmg_nemesis

> Root interface and package manager for Hyundai, Kia and Genesis Android head units.

## The problem
The manufacturer's Gen5W head units do not offer the features their owners would like to add.

## What it actually does
Installs packages and runs privileged commands on S5W_M units, version 250818 or later. A Manager app drives a native C daemon that installs, verifies signatures and applies packages. LivePatch mounts modified files on `/data` without writing to `/system`. Package store and USB installer.

## How it is wired
```mermaid
flowchart TD
  A["MainActivity.java"] --> B["StoreActivity.java"]
  A --> C["PackageManagerActivity.java"]
  C --> D["native/pkg.c"]
  D --> E["native/verify.c"]
  F["native/main.c"] --> G["native/livepatch.c"]
  H["porter/src/porter/Main.java"] --> G
```

## Trying it
No command: download the latest release and follow the installation guide in the wiki (not reproduced in the README).

## Cost and gotchas
Free, but risky: the README says you alone are responsible for what you do to your car. Specific hardware required (S5W_M, not S5W_L). A full `/data` can wipe the data of all apps.

## What it is not
Not a general-purpose tool: it targets only one family of head units. The README also warns against using the wiki's "Internals" pages with advanced LLMs.

## Alternatives
No alternative named in the README.

## For you
Ignore: car modding unrelated to data, AI or MLOps, with a real hardware risk.
