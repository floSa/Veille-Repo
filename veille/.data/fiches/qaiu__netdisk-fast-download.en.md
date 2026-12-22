# qaiu/netdisk-fast-download

> Service converting share links from cloud drives, mostly Chinese ones, into direct links.

## The problem
Downloading from these services goes through web pages that are hard to script.

## What it actually does
Exposes an API that redirects to the file or returns the link as JSON, folders included.
One parser per provider, with cache, proxy and cookie or token authentication.
Java Vert.x backend and Vue interface.

## How it is wired
```mermaid
flowchart TD
  VUE["web-front"] --> WEB["web-service"]
  WEB --> PAR["parser"]
  WEB --> CORE["core"]
  CORE --> DB["core-database"]
  DOC["Dockerfile"] --> WEB
```

## Trying it
```bash
docker pull ghcr.io/qaiu/netdisk-fast-download:latest
mvn clean
mvn package -DskipTests
```

## Cost and gotchas
Free, with a professional version for some providers. Java 17 to build.
The sample AES key for the `auth` parameter is public: change it, and keep an eye on the accounts you supply.

## What it is not
Does not lift rate limits or VIP rights.
Parsers break when providers change, and abuse leads to bans.

## Alternatives
No alternative named in the README.

## For you
Skip: only useful with Chinese cloud drives, and fragile.
