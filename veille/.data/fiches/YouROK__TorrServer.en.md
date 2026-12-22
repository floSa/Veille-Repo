# YouROK/TorrServer

> Server that streams torrents over HTTP without prior download, for screens and players.

## The problem
Watching torrent content means waiting for its full download.
Connected TVs handle this protocol poorly.

## What it actually does
It caches the pieces and serves them over HTTP, with an adjustable cache size.
It offers a web interface, an API, Torznab search, DLNA and an IP address firewall.
The gst builds add remuxing and HLS transcoding.
An MCP server lets an agent manage the torrents.

## How it is wired
```mermaid
flowchart TD
  srv["server/server.go"] --> web["server/web"]
  srv --> set["server/settings"]
  web --> tor["server/torr"]
  web --> gst["server/gstreamer"]
  srv --> bot["server/tgbot"]
  fe["web/src"] --> gen["gen_web.go"]
  gen --> web
```

## Trying it
```bash
docker run --rm -d --name torrserver -p 8090:8090 ghcr.io/yourok/torrserver:latest
```

## Cost and gotchas
Free; by default the server listens on all interfaces and authentication is enabled with `-a`.
The gst version requires GStreamer 1.22 or later.

## What it is not
Not a content catalogue: you have to provide the torrents or indexers.
The legality of what you stream remains your responsibility.

## Alternatives
None named in the README.

## For you
Skip it: a personal media server; only its MCP endpoint may be of interest as an example of a tool exposed to an agent.
