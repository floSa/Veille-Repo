# http-party/node-http-proxy

> Programmable HTTP and WebSocket **proxy library** for Node.

## The problem
Relaying requests and WebSockets by hand in Node is error-prone.

## What it actually does
Creates a proxy with `web` and `ws`, rewrites headers, cookies and redirects, handles HTTPS.
Events allow intercepting requests and responses.
Used to build reverse proxies or load balancers.

## How it is wired
```mermaid
flowchart TD
  IDX["index.js"] --> HI["http-proxy/index.js"]
  HI --> WI["web-incoming.js"]
  HI --> WO["web-outgoing.js"]
  HI --> WS["ws-incoming.js"]
  WI --> CM["common.js"]
```

## Trying it
```bash
npm install http-proxy --save
```

## Cost and gotchas
Node. Errors must be listened for and handled yourself. More than 600 open issues.

## What it is not
Not a ready-to-configure proxy server.
No automatic error handling of relayed messages.

## Alternatives
None named in the README.

## For you
Ignore: a Node building block, to which you will prefer Python tooling or a ready-made proxy.
