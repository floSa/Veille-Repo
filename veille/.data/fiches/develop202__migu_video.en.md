# develop202/migu_video

> **Node service** producing a Migu Video channel list for IPTV players.

## The problem
Watching Migu channels in an IPTV player requires playback addresses that expire.

## What it actually does
Fetches the channel list and computes the playback addresses.
Produces `interface.txt` and the `playback.xml` guide.
Served by `app.js` or regenerated periodically, with quality options.

## How it is wired
```mermaid
flowchart TD
  CFG["config.js"] --> APP["app.js"]
  APP --> FL["utils/fetchList.js"]
  FL --> AU["utils/androidURL.js"]
  AU --> DD["utils/ddCalcuURL.js"]
  FL --> IT["interface.txt"]
  APP --> PB["utils/playback.js"]
```

## Trying it
```bash
docker pull develop767/migu_video:latest
docker run -p 1234:1234 --name migu_video develop767/migu_video
```

## Cost and gotchas
The author warns that signing in with an account gets it banned. A mainland China IP is required.
The rights to the content are not held by the repository.

## What it is not
It is not an official Migu service.
It is not usable outside China without difficulty.

## Alternatives
None cited in the README.

## For you
Skip it, as the legal and account risk is real and the use has no link with data.
