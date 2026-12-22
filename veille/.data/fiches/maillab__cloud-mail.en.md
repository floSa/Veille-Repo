# maillab/cloud-mail

> **Serverless email** on Cloudflare, for creating mailboxes on a personal domain.

## The problem
Hosting a mail server is costly and hard to maintain.

## What it actually does
A Hono Worker receives emails and stores them in D1, attachments in R2, cache in KV.
Sending goes through Resend; a Vue 3 interface manages mailboxes and roles.
APIs, forwarding to Telegram and code recognition via Workers AI are advertised.

## How it is wired
```mermaid
flowchart TD
  user["Navigateur"] --> fsrc["mail-vue/src"]
  fsrc --> bidx["mail-worker/src/index.js"]
  bidx --> bsrc["api, service, dao, email"]
  bsrc --> d1["D1"]
  bsrc --> r2["R2"]
  bsrc --> kv["KV"]
```

## Trying it
No command documented in the README, which refers to deployment documentation.

## Cost and gotchas
A domain, a Cloudflare account and a Resend account for sending. Quotas apply; pricing is not specified.

## What it is not
Not a classic IMAP or SMTP server.
Deliverability of outgoing mail depends on a third-party provider.

## Alternatives
No alternative named in the README.

## For you
Skip it: a Cloudflare webmail does not help with data or AI work, apart from an occasional need for test addresses.
