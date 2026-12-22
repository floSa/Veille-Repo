# nelvko/clash-for-linux-install

> **Former name of clashctl**: installing and controlling the Mihomo proxy on Linux.

## The problem
Installing and administering a proxy client on a Linux server by hand is repetitive.

## What it actually does
Same tree and same README as `nelvko/clashctl`.
`install.sh` prepares the service, `clashctl.sh` dispatches the commands: activation, subscriptions, TUN mode, updating.

## How it is wired
```mermaid
flowchart TD
  INST["install.sh"] --> SD["scripts/init/systemd.sh"]
  CTL["clashctl.sh"] --> ON["on.sh et off.sh"]
  CTL --> SUB["sub.sh"]
  ON --> SVC["lib/service.sh"]
  SUB --> CONV["lib/convert.sh"]
  SVC --> LOCK["lib/operation-lock.sh"]
```

## Trying it
```bash
clashctl on
clashctl update
clashctl upgrade
```

## Cost and gotchas
Free; the proxy subscription is on you. Installation via `curl | bash` through a third-party accelerator.

## What it is not
It is not a project distinct from clashctl: it is a duplicate in the catalogue.
No proxy server provided.

## Alternatives
nelvko/clashctl: current name of the same project.

## For you
Skip it: a duplicate of a network tool already of no data interest.
