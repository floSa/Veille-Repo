# PerformanC/ReZygisk

> Open source implementation of Zygisk for Android devices rooted with KernelSU, APatch or Magisk.

## The problem
Recent versions of Zygisk Next are no longer open, so they cannot be audited although they run as root.

## What it actually does
Fork of Zygisk Next rewritten in C, which provides the Zygisk API to modules.
A `zygiskd` daemon and an injector load modules into processes spawned from Zygote.
In-house linker and web management interface.

## How it is wired
```mermaid
flowchart TD
  M3["service.sh"] --> Z1["zygiskd main.c"]
  Z1 --> Z2["zygiskd.c"]
  Z2 --> Z3["root_impl"]
  M3 --> L1["ptracer monitor.c"]
  L1 --> L2["injector entry.c"]
  W1["webroot"] -.-> Z2
```

## Trying it
No documented command: flash the `release` zip from the root manager, then reboot.

## Cost and gotchas
Free, GPL-3.0. Requires a rooted device; disable Magisk's built-in Zygisk.

## What it is not
Not a rooting tool in itself.
A root module has access to the whole system: the risk is real.

## Alternatives
Zygisk Next is cited as the origin, now closed source, with no repository given.

## For you
Skip: modification of a rooted phone, unrelated to your job.
