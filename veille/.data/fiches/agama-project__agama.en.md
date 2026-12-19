# agama-project/agama

> New service-based Linux installer, born in the YaST team, for SUSE and openSUSE.

## The problem
YaST is old: complex architecture, modern interfaces hard to build, sharing logic with Salt or Ansible is painful.

## What it actually does
A Linux installer split into services, with a web interface in the local or remote browser. Try it through a live ISO image to boot in a virtual machine. Remote access is at `https://$IP` or `https://agama.local`. It is also meant to serve future SUSE projects.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.

```mermaid
flowchart TD
  A["ISO live"] --> B["Services Agama"]
  B --> C["Serveur web"]
  C --> D["Interface web"]
  D --> E["Navigateur local ou distant"]
```

## Trying it
No documented command: download the ISO from the openSUSE Build Service, boot it in a virtual machine, then open `https://$IP` or `https://agama.local`.

## Cost and gotchas
Free. A VM or a machine to install on. README warning: do not use `.local` names on an untrusted network, an attacker can steal the root password.

## What it is not
Not an AI tool nor a cluster configuration tool. It replaces YaST without taking over its whole scope.

## Alternatives
- YaST: the historical installer it succeeds.

## For you
Ignore: an operating system installer, only useful if you administer SUSE machines.
