# dreamhunter2333/cloudflare_temp_email

> **Temporary email** self-hosted on Cloudflare's free services, with a web interface.

## The problem
Testing sign-ups or email sending with your real address clutters your inbox and exposes your data.

## What it actually does
A Worker receives the mail, parses it in Rust WASM and stores it in D1.
Vue interface, admin console, Telegram bot and SMTP/IMAP proxy in Python.
Verification code extraction with Workers AI, sending with DKIM, webhooks.
A skill lets an AI agent consume the messages.

## How it is wired
```mermaid
flowchart TD
  FE["frontend/App.vue"] --> API["mails_api/index.ts"]
  WK["worker.ts"] --> EM["email/index.ts"]
  EM --> WASM["mail-parser-wasm"]
  EM --> DB["db/schema.sql D1"]
  API --> DB
  PX["smtp_proxy_server"] --> API
```

## Trying it
No deployment command in the README: see the linked deployment documentation.

## Cost and gotchas
Cloudflare account and domain required; being free depends on its quotas. Documentation mostly in Chinese.
The author reserves the project for learning and personal use.

## What it is not
Not a complete mail server independent of Cloudflare.
To be exposed with rate limits and Turnstile to avoid abuse.

## Alternatives
No alternative named in the README.

## For you
Worth watching to give agents or tests a disposable inbox that you control.
