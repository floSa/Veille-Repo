# stalwartlabs/stalwart

> **Mail and collaboration server** in Rust, for those who host their own messaging.

## The problem
Assembling SMTP, IMAP, antispam, calendars and contacts takes several pieces of software to maintain.

## What it actually does
A single server exposes JMAP, IMAP, POP3, SMTP, CalDAV, CardDAV and WebDAV.
It verifies DKIM, SPF and DMARC, filters spam, optionally with an LLM.
Storage is pluggable and a web interface administers everything.

## How it is wired
```mermaid
flowchart TD
  MAIN["main.rs"] --> BOOT["boot.rs"]
  BOOT --> SMTP["smtp inbound"]
  BOOT --> IMAP["imap session"]
  SMTP --> SPAM["spam-filter"]
  SPAM --> ING["ingest.rs"]
  IMAP --> ING
  ING --> STORE["store.rs"]
```

## Trying it
No command in the README; it points to the Linux, Windows and Docker guides at stalw.art/docs.

## Cost and gotchas
You need a domain and careful DNS setup. The license is not identified in the catalogue despite the "open-source" mention.

## What it is not
Not a turnkey consumer webmail.
Hosting your own mail remains an operational burden.

## Alternatives
No alternative named in the README.

## For you
Watch: interesting for self-hosted infrastructure, but clarify the license before any use.
