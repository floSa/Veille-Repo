# aiyakuaile/easy_tv_live

> Cross-platform **IPTV player**, Android phones and TVs, for playing m3u lists.

## The problem
TVs and mobiles have no simple player for personal channel lists.
A remote control makes text entry painful.

## What it actually does
It reads m3u and txt sources, merges and groups channels, and displays the programme guide.
It handles Basic authentication, a custom User-Agent and remote configuration.
Default sources come from IPTV-ORG, synchronised twice a day.

## How it is wired
```mermaid
flowchart TD
  M["lib/main.dart"] --> HP["live_home_page.dart"]
  M --> TV["lib/tv/tv_page.dart"]
  HP --> SUB["subscribe_page.dart"]
  SUB --> M3U["m3u_util.dart"]
  M3U --> HTTP["http_util.dart"]
  HP --> EPG["epg_util.dart"]
```

## Trying it
No documented command: install the published binaries.

## Cost and gotchas
Free. Version 3 requires Android 7, iOS 15.6 or macOS 11. The iOS IPA has to be signed yourself, and channel availability is not guaranteed.

## What it is not
Not a provider of content or broadcasting rights.

## Alternatives
None cited in the README.

## For you
Skip, since it is a TV player of no interest for a data or AI profile.
