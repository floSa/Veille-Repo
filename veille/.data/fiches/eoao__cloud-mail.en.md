# eoao/cloud-mail

> **Self-deployed email service** on Cloudflare Workers, with several mailboxes on one domain.

## The problem
Hosting your own mail requires a server and maintenance.

## What it actually does
Receives and sends email (sending via Resend), attachments in R2, data in D1.
Roles, administration, statistics, user creation API, relay to Telegram.
Workers AI spots verification codes.

## How it is wired
```mermaid
flowchart TD
  APP["App.vue"] --> API["email-api.js"]
  API --> ES["email-service.js"]
  ES --> RS["resend-service.js"]
  ES --> AT["att-service.js"]
  AT --> R2[("R2")]
  IN["email.js entrant"] --> TG["telegram-service.js"]
```

## Trying it
No documented command in the README; it points to the deployment documentation.

## Cost and gotchas
A domain, a Cloudflare account and a Resend account; free tier quotas to watch. Documentation mostly in Chinese.

## What it is not
Not independent of Cloudflare.
Account creation by API means you must limit abuse.

## Alternatives
None named in the README.

## For you
Skip: personal email, with no contribution to data or MLOps.
