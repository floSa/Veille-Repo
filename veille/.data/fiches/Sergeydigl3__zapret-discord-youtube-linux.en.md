# Sergeydigl3/zapret-discord-youtube-linux

> **Bash scripts that install zapret on Linux to get around YouTube throttling.**

## The problem
When an internet provider throttles or filters YouTube through deep packet inspection, configuring zapret by hand on Linux means choosing a strategy, writing nftables rules and creating a service.

## What it actually does
The `service.sh` script downloads the `nfqws` binary and Flowseal's strategies at pinned versions, then runs the chosen strategy on a network interface.
It applies the nftables rules, reads `conf.env` and installs a service for systemd, OpenRC, runit, s6 or dinit.
`auto_tune` scripts try the strategies one by one and record those that give access to the tested domains.
It is an adapter: the technique comes from zapret and Flowseal.

## How it is wired
```mermaid
flowchart TD
    U["Utilisateur"] --> S["service.sh"]
    S --> D["Stratégies Flowseal et nfqws téléchargés"]
    C["conf.env"] --> S
    S --> N["nftables"]
    S --> Q["nfqws"]
    S --> I["Service système"]
    I --> Q
```

## Trying it
```bash
git clone https://github.com/Sergeydigl3/zapret-discord-youtube-linux.git
cd zapret-discord-youtube-linux
./service.sh download-deps --default
./service.sh
```

## Cost and gotchas
Free, but works only with nftables and requires administrator rights. `setup-permissions` adds a passwordless rule for nft and nfqws, to be weighed before enabling it.
No declared license. The legality of circumvention depends on the country.

## What it is not
Neither a VPN nor an anonymity tool: traffic is neither encrypted nor relayed.
No guarantee of unblocking; automatic tuning is announced as experimental.

## Alternatives
- Snowy-Fluffy's version: another third-party adaptation mentioned by the README.

## For you
Skip for a data or AI profile: it is a network setting specific to a filtering context, of no value for your work.
