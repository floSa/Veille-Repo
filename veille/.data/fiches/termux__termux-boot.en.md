# termux/termux-boot

> Termux **module** that runs scripts when an Android phone boots.

## The problem
Services started in Termux do not restart after a reboot.

## What it actually does
Catches the boot event and runs, in alphabetical order, the scripts placed in `~/.termux/boot/`.

## How it is wired
```mermaid
flowchart TD
  B["diffusion de démarrage"] --> R["BootReceiver.java"]
  R --> J["BootJobService.java"]
  J --> S["scripts ~/.termux/boot"]
  A["BootActivity.java"] --> M["AndroidManifest.xml"]
  M --> R
```

## Trying it
```bash
mkdir -p ~/.termux/boot/
```
Then place in it a script calling `termux-wake-lock` and `sshd`.

## Cost and gotchas
You must open the app once, and it must be signed with the same key as Termux: changing source forces you to reinstall everything.

## What it is not
Not a service manager: no restart or supervision.

## Alternatives
termux-services: to supervise services, as a complement.

## For you
Skip it, unless you run a small test server on an old phone.
