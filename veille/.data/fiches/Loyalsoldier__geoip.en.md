# Loyalsoldier/geoip

> **GeoIP files regenerated every week** in several formats, with the tool to customise them.

## The problem
Each routing software expects its own format of IP-by-country database.

## What it actually does
Publishes dat, mmdb, SRS, MRS, Clash, Surge files and Nginx lists every Thursday.
Starts from MaxMind GeoLite2 and replaces the mainland China ranges.
Adds categories by provider (Cloudflare, Google, Telegram, Tor).
A command-line Go tool converts and composes your own files.

## How it is wired
```mermaid
flowchart TD
  CFG["config.json"] --> CONV["convert.go"]
  CONV --> INST["lib/instance.go"]
  IN["maxmind_country_csv_in.go"] --> CONT["lib/container.go"]
  INST --> CONT
  CONT --> DAT["dat_out.go"]
  CONT --> SRS["srs_out.go"]
  CONT --> MRS["mrs_out.go"]
```

## Trying it
No installation command in the part of the README read: the files are downloaded from the `release` branch, for example `https://raw.githubusercontent.com/Loyalsoldier/geoip/release/Country.mmdb`.

## Cost and gotchas
Free, under CC-BY-SA-4.0 (share alike). `Country.mmdb` is less accurate per country than `Country-without-asn.mmdb`.

## What it is not
It is not fine-grained geolocation: country or provider granularity.
These are not the official MaxMind data, which are modified.

## Alternatives
None named in the README.

## For you
Skip: designed for proxy routing; to enrich logs, the official GeoLite2 files avoid the modifications.
