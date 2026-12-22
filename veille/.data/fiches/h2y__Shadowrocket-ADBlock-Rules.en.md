# h2y/Shadowrocket-ADBlock-Rules

> Shadowrocket **rule files** on iOS: ad filtering and choice between proxy and direct.

## The problem
On iOS, choosing by hand which domains go through a proxy and blocking ads is tedious.
Without up-to-date lists, sites stay unreachable or ads get through.

## What it actually does
Python scripts convert GFWList, the EasyList lists and the top 500 sites into `.conf` files.
Manual lists and templates are merged by `build_confs.py`.
Several variants: blacklist, whitelist, domestic split, with or without ads.
The author announces that updates have stopped.

## How it is wired
```mermaid
flowchart TD
  auto["factory/auto_build.sh"] --> gf["factory/gfwlist.py"]
  auto --> ad["factory/ad.py"]
  gf --> res["factory/resultant/gfw.list"]
  ad --> res
  res --> bc["factory/build_confs.py"]
  mp["factory/manual_proxy.txt"] --> bc
  bc --> conf["sr_top500_banlist_ad.conf"]
```

## Trying it
No documented command. The README asks you to scan a rule's QR code from the "Configuration" page in Shadowrocket.

## Cost and gotchas
The files provide no proxy access: you need Shadowrocket and a separate node provider.
The README promotes a provider with an invitation link.

## What it is not
Not a standalone circumvention tool, only rule text.
The lists are frozen: ad filtering degrades over time.

## Alternatives
No alternative named in the README.

## For you
Ignore: a project archived for years and unrelated to data or AI.
