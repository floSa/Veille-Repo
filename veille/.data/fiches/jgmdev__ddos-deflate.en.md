# jgmdev/ddos-deflate

> **Bash script** that bans, at the firewall, addresses opening too many connections to a server.

## The problem
A small server can be saturated by massive connections coming from a few addresses.

## What it actually does
It counts connections per address with `ss` and blocks beyond a threshold via iptables, ipfw, APF or CSF.
Whitelists of addresses and hosts, automatic unblocking after 600 seconds by default, email alerts.
It runs as a daemon or a cron job.

## How it is wired
```mermaid
flowchart TD
  I1["install.sh"] --> S1["ddos.sh"]
  S2["ddos.service"] --> S1
  C1["ddos.conf"] --> S1
  C2["ignore.ip.list"] --> S1
  C3["ignore.host.list"] --> S1
  S1 --> S4["ddos.logrotate"]
```

## Trying it
```bash
wget https://github.com/jgmdev/ddos-deflate/archive/master.zip -O ddos.zip
unzip ddos.zip
cd ddos-deflate-master
./install.sh
```

## Cost and gotchas
Root required. A badly set threshold or a forgotten whitelist can cut off your access to the server.
Dependencies to be installed by hand on some distributions.

## What it is not
It is not protection against volumetric attacks that saturate the link.
The repository has not moved since 2021.

## Alternatives
None named in the README.

## For you
Skip, because it is old and a managed firewall or a proxy protects an inference service better.
