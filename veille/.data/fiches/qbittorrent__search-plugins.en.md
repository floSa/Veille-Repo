# qbittorrent/search-plugins

> **The Python torrent search plugins** used by the qBittorrent client.

## The problem
Searching for a torrent means going through each site separately.
Each site has its own result format.

## What it actually does
Provides one Python file per site in `nova3/engines` (piratebay, eztv, torrents-csv, jackett).
`versions.txt` tracks each plugin's version, and tests check them.
The wiki explains how to write or install a plugin.
Maintenance is community-driven, without direct management by the qBittorrent team.

## How it is wired
```mermaid
flowchart TD
  wiki["wiki/How-to-write-a-search-plugin.md"] --> pb["engines/piratebay.py"]
  pb --> ver["engines/versions.txt"]
  jk["engines/jackett.py"] --> ver
  ez["engines/eztv.py"] --> ver
  tests["tests/test_piratebay.py"] --> pb
  just["nova3/justfile"] --> tests
```

## Trying it
No command in the README; it points to the installation wiki.

## Cost and gotchas
Free. Respecting copyright is on you, and the queried sites may disappear or be risky.
The maintainers no longer accept new official plugins.

## What it is not
It is not the qBittorrent client.
It is not a standalone search engine.

## Alternatives
No alternative named; the wiki lists unofficial plugins.

## For you
Skip: torrent search, outside the data and AI scope, with a legal risk depending on use.
