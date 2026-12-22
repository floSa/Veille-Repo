# Glimesh/broadcast-box

> WebRTC server in Go for streaming video or a screen with sub-second latency.

## The problem
Conventional streaming adds several seconds of delay.

## What it actually does
Receives a stream over WHIP (OBS, FFmpeg, GStreamer, browser) and redistributes it over WHEP.
Offers token profiles, authorisation webhooks, an admin portal, statistics and data channels.
React frontend served by the server.

## How it is wired
```mermaid
flowchart TD
  M["main.go"] --> ENV["internal/environment"]
  M --> S["internal/server"]
  S --> R["internal/webrtc"]
  W["web/src"] --> S
  S --> H["webhook-server"]
  D["docker-compose.yaml"] --> M
```

## Trying it
```bash
export URL=my-server.com
docker-compose up -d
ffmpeg -re -i video-test.mp4 -bf 0 -f whip -authorization ffmpeg-test https://b.siobud.com/api/whip
```

## Cost and gotchas
A server with UDP open (`net=host` on cloud). By default, anyone can stream on an unreserved key. WHIP requires FFmpeg 8.

## What it is not
Not a CDN or a recording service (an external example does that).

## Alternatives
None named in the README.

## For you
Worth watching for real-time demos or a camera feed into a vision model.
