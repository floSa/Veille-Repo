# marcopiovanello/yt-dlp-web-ui

> A **self-hosted web interface** for driving yt-dlp from a NAS or a server.

## The problem
Running yt-dlp from the command line on a remote server is impractical.
So is tracking upcoming live streams by hand.

## What it actually does
React frontend, Go server over RPC and REST, optional JWT.
Queue with limited concurrency, scheduled subscriptions, live stream monitoring.
OpenAPI interface at `/openapi`.

## How it is wired
```mermaid
flowchart TD
  H["Home.tsx"] --> C["rpcClient.ts"]
  C --> R["server/rpc/service.go"]
  R --> Q["message_queue.go"]
  Q --> D["downloaders/generic.go"]
  S["subscription/runner.go"] --> D
  L["livestream/monitor.go"] --> D
```

## Trying it
```bash
docker pull marcobaobao/yt-dlp-webui
docker run -d -p 3033:3033 -v <your dir>:/downloads marcobaobao/yt-dlp-webui
```

## Cost and gotchas
Authentication is disabled by default and the server listens on all interfaces.
The repository is archived; respect the terms of the sites you download from.

## What it is not
It is not a public download site.
No more fixes to expect.

## Alternatives
None named in the README.

## For you
Skip it: an archived repository, therefore fragile as soon as sites change; yt-dlp alone is enough to build a dataset.
