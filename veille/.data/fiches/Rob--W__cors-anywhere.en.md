# Rob--W/cors-anywhere

> **Node proxy** that adds CORS headers to a browser's requests.

## The problem
The browser blocks calls to a third-party API that does not send CORS headers.

## What it actually does
The target URL is placed in the path; the proxy validates it, relays and adds the headers.
Allowed or blocked origin lists, rate limiting, required headers.
User credentials are forbidden.

## How it is wired
```mermaid
flowchart TD
  CL["Navigateur"] --> SRV["server.js"]
  SRV --> COR["lib/cors-anywhere.js"]
  COR --> RL["lib/rate-limit.js"]
  COR --> TLD["regexp-top-level-domain.js"]
  COR --> CIB["API cible"]
```

## Trying it
```bash
export PORT=8080
export CORSANYWHERE_WHITELIST=https://example.com,http://example.com
node server.js
```

## Cost and gotchas
Hosting is on you. Without an origin list, it is an open proxy exploitable by anyone.
The demo server requires registration.

## What it is not
Not a turnkey production solution; fixing CORS on the API side is still preferable.

## Alternatives
None named in the README.

## For you
Skip: at most a prototype stopgap, and the repo has not moved since 2024.
