# flectar/mail

> Native Rust mail client for mail, calendars and contacts, light on memory.

## The problem
Mail clients are often wrapped browsers, slow and memory-hungry.

## What it actually does
Cross-platform client (Linux, Windows, macOS, Android, iOS via sideload) for IMAP, POP3, SMTP, JMAP, CalDAV and CardDAV, Gmail and Microsoft 365. Renders mail HTML with Blitz, a Rust engine, without a WebView or scripts. The README claims about 18 MiB of private memory at idle versus 244 MiB for Thunderbird (the authors' measurements).

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart LR
  UI["Interface native Rust"] --> SYNC["Synchronisation locale"]
  SYNC --> ACC["IMAP, POP3, JMAP, CalDAV, CardDAV"]
  UI --> BL["Rendu HTML Blitz"]
  SYNC --> DB[("Données locales hors ligne")]
```

## Trying it
```bash
cargo run --bin flectar-mail
```
Packages are on GitHub Releases.

## Cost and gotchas
Free. Unstable pre-release versions: Windows unsigned, macOS ad hoc signed without notarization. No built-in Gmail sign-in until Google verification (a paid annual security assessment) is funded.

## What it is not
Not yet a reliable replacement client: HTML rendering is experimental and some complex emails display badly. AGPL license.

## Alternatives
Thunderbird: cited in the comparison, more mature but heavier on memory.

## For you
Ignore for a data, AI or MLOps profile: a pre-release mail client, unrelated to your field.
