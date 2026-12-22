# hufrea/byedpi

> Local SOCKS proxy against deep packet inspection filtering, for censored networks.

## The problem
Inspection equipment blocks some sites by reading the start of connections.

## What it actually does
Listens as SOCKS locally and modifies the first outgoing packets: splitting, disordering, fake packets.
Automatically switches strategy on a cut or redirect.
Can be limited to domains, addresses, ports or protocols.

## How it is wired
```mermaid
flowchart TD
  MAIN["main.c"] --> PRX["proxy.c"]
  PRX --> EV["conev.c"]
  PRX --> DS["desync.c"]
  DS --> PK["packets.c"]
  DS --> EXT["extend.c"]
```

## Trying it
```bash
make
ciadpi --disorder 1 --auto=torst --tlsrec 1+s
```

## Cost and gotchas
Free; settings to be found by trial and error depending on the provider and system. Documentation mainly in Russian.
Circumventing filtering may break the law or the policy of the network used.

## What it is not
Not a VPN: neither encryption nor anonymity added.
Some techniques disrupt intermediate equipment.

## Alternatives
bol-van/zapret, cited as a source of ideas on the same subject.

## For you
Ignore: network circumvention unrelated to your job and risky on a corporate network.
