# sartoopjj/thefeed

> **Feed reader and messenger** over DNS queries, for censored networks where only DNS gets through.

## The problem
When a network blocks the web, you can no longer read Telegram or X, or write to your relatives.

## What it actually does
A server outside the censorship fetches Telegram channels and X accounts and answers with AES-256-encrypted DNS TXT records.
The client, with a web interface, queries resolvers, tests and ranks them. End-to-end encrypted messaging is optional, and a GitHub relay serves large media.

## How it is wired
```mermaid
flowchart TD
  WB["web.go"] --> FE["fetcher.go"]
  FE --> RS["resolver.go"]
  RS --> SD["server/dns.go"]
  SS["server.go"] --> TG["telegram.go"]
  SS --> XP["xpublic.go"]
  SS --> SD
```

## Trying it
```bash
cp .env.example .env && nano .env
docker compose up -d
docker compose logs -f
make build
```

## Cost and gotchas
The server requires a domain, an NS delegation and open UDP port 53.
The X part is broken (Nitter archived), and the GitHub relay repository grows without end.

## What it is not
It is not a general-purpose Internet tunnel: it serves feeds and messaging, at low bandwidth.
Anyone with the passphrase can read the channel messages.

## Alternatives
Not documented: the README names no competitor.

## For you
Skip unless you need access under censorship, since the topic is far from data; the compression and DNS protocol are still an interesting technical read.
