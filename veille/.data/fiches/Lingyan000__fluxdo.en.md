# Lingyan000/fluxdo

> **Unofficial Flutter client** for the Linux.do forum, on mobile and desktop, in Chinese.

## The problem
Browsing a forum from a mobile browser is not very comfortable.
The network may also suffer from DNS pollution.

## What it actually does
Reading, posting, search, real-time notifications, favourites and a Markdown editor.
A DoH proxy with ECH written in Rust is built in.
Android, iOS, Windows, macOS and Linux are targeted.

## How it is wired
```mermaid
flowchart TD
  P["lib/pages"] --> S["lib/providers"]
  P --> M["lib/modules"]
  M --> F["Linux.do"]
  SV["lib/services"] --> N["services/network"]
  N --> D["core/doh_proxy"]
  D --> F
```

## Trying it
```bash
git clone https://github.com/Lingyan000/fluxdo.git
cd fluxdo
melos bootstrap
just sync
just run -- -d windows
```

## Cost and gotchas
Building requires Flutter, Rust and `just`.
You need a Linux.do account to take part.

## What it is not
It is neither an official client nor a generic forum client.

## Alternatives
None named in the README.

## For you
Skip unless you frequent Linux.do: the interest is limited to that community.
