# mjl-/mox

> **Complete mail server** in Go, to self-host your domain with little maintenance.

## The problem
Setting up a mail server means assembling SMTP, IMAP, SPF/DKIM/DMARC and anti-spam.
The complexity pushes people toward the big providers.

## What it actually does
Brings together SMTP, IMAP4, webmail, web administration, ACME, DANE and MTA-STS.
Filters spam with Bayesian learning and per-user reputation.
Offers an HTTP/JSON API, webhooks and Prometheus metrics.

## How it is wired
```mermaid
flowchart TD
  M["serve.go"] --> S["smtpserver/"]
  M --> I["imapserver/"]
  S --> J["junk/"]
  S --> ST["store/"]
  I --> ST
  ST --> Q["queue/"]
  Q --> C["smtpclient/"]
```

## Trying it
```bash
GOBIN=$PWD CGO_ENABLED=0 go install github.com/mjl-/mox@latest
./mox quickstart you@example.com
```

## Cost and gotchas
Free, MIT, but a dedicated machine, a domain, DNS records and an IP with good reputation are needed. Go 1.24 to compile.

## What it is not
No backup MX nor access to mailboxes through the file system.
Young: expect bugs; Windows does not support server mode.

## Alternatives
not documented in the README.

## For you
Watch: `mox localserve` lets you test sending alert emails locally without setting up a server.
