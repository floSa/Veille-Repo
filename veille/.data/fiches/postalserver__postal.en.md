# postalserver/postal

> **Self-hosted mail server** for websites, in place of services like SendGrid.

## The problem
Sending services are paid and hold your messages and your sending reputation.

## What it actually does
Ruby on Rails application with a web interface and HTTP API.
An SMTP server receives, workers process the queue and an SMTP client delivers.
DKIM signing, anti-spam filters, webhooks and Prometheus metrics.

## How it is wired
```mermaid
flowchart TD
  U["Utilisateurs et API"] --> CT["app/controllers"]
  CT --> DB["Base principale"]
  SMTP["smtp_server"] --> Q["message_dequeuer"]
  Q --> MDB["lib/postal/message_db"]
  Q --> W["app/lib/worker"]
  W --> OUT["smtp_client"]
  W --> WH["webhooks"]
```

## Trying it
No command documented in the README; see the installation instructions.

## Cost and gotchas
Free, MIT, but the server, database, DNS and IP address reputation are yours to manage. Ruby is required.

## What it is not
Not a mail client for reading your email.
Does not guarantee deliverability.

## Alternatives
- SendGrid, Mailgun, Postmark: managed services cited by the README, simpler to operate.

## For you
Skip it, since running a mail server costs more than a pipeline's few alerts, which a managed service covers.
