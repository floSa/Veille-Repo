# anonaddy/anonaddy

> **Email forwarding through aliases**, hosted or self-hosted, to protect your real address.

## The problem
Giving out the same address everywhere exposes you to spam, leaks and account cross-referencing.

## What it actually does
Creates aliases forwarded to your recipients, lets you reply without revealing the address, optionally encrypts with GPG. A Laravel application wired to Postfix, with interface and API.

## How it is wired
```mermaid
flowchart TD
  PF["postfix/AccessPolicy.php"] --> M["app/Models"]
  R["routes"] --> H["app/Http"]
  H --> M
  M --> N["app/Notifications"]
  CO["app/Console"] --> M
  M --> DB["database/migrations"]
```

## Trying it
No command documented in the excerpt; the README points to a self-hosting section.

## Cost and gotchas
Self-hosting requires a server, DNS (MX, SPF, DKIM, DMARC) and PHP. The hosted offer limits bandwidth and aliases on the free tier.

## What it is not
Not a mailbox: messages are relayed and stored only on failure, if the option is enabled.

## Alternatives
No alternative named in the README.

## For you
Keep an eye on it: handy for compartmentalising sign-ups to AI services, but self-hosting a mail server is heavy.
