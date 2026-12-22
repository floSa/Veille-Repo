# apache/httpd

> Apache HTTP web server, modular, for hosting sites and proxies.

## The problem
Serving HTTP with authentication, filters and proxying.

## What it actually does
The `server` core accepts connections according to the MPM and calls the modules.
Modules for authentication, filtering, proxying and certificates.
The README is nearly empty: description based on the code.

## How it is wired
```mermaid
flowchart TD
  OS["os"] --> SRV["server"]
  SRV --> MPM["server/mpm"]
  SRV --> AAA["modules/aaa"]
  SRV --> PROXY["modules/proxy"]
  SRV --> FIL["modules/filters"]
  MD["modules/md"] --> SRV
```

## Trying it
No command documented.

## Cost and gotchas
Free, Apache-2.0. Installation and configuration are not documented in the README.

## What it is not
Not an application or model server.
This repository is the source, not a ready-to-use package.

## Alternatives
No alternative named in the README.

## For you
Skip as a watch topic: a well-known building block, obtained from the system package.
