# nelvko/clashctl

> **Installs and controls** the Mihomo proxy core on Linux from the shell.

## The problem
Installing Mihomo, its system service and its subscriptions by hand is repetitive.

## What it actually does
`install.sh` drops in the core, the web panel and the service (systemd or OpenRC).
`clashctl` enables the terminal proxy, manages subscriptions, nodes, TUN mode and updates.
Works as root or as an ordinary user, with Bash, Zsh and Fish.

## How it is wired
```mermaid
flowchart TD
  INST["install.sh"] --> SD["scripts/init/systemd.sh"]
  CTL["clashctl.sh"] --> ON["on.sh et off.sh"]
  CTL --> SUB["sub.sh"]
  ON --> SVC["lib/service.sh"]
  SUB --> CONV["lib/convert.sh"]
  SUB --> CFG["lib/config.sh"]
```

## Trying it
```bash
clashctl sub add --use "<订阅链接>"
clashctl on
curl -I https://www.google.com
```

## Cost and gotchas
Free, but the proxy subscription is on you. Installation goes through `curl | bash` and a third-party GitHub accelerator: review before running. Uninstalling deletes the data.

## What it is not
Provides no proxy server.
The README displays sponsor ads and reminds you to comply with applicable law; documentation in Chinese.

## Alternatives
None named in the README.

## For you
Skip it: a personal network tool, off topic for data and MLOps.
