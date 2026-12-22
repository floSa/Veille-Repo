# MercuryTechnologies/mercury-cli

> **Official CLI for managing Mercury accounts, cards and payments from the terminal.**

## The problem
Automating Mercury banking operations otherwise means calling the API by hand or going through the website.

## What it actually does
Commands per resource: accounts, payments, transactions, cards, invoices, statements, webhooks.
OAuth login or API token; JSON, YAML or exploratory output with GJSON filter.

## How it is wired
```mermaid
flowchart TD
  A["main.go"] --> B["cmd.go"]
  B --> C["account.go"]
  B --> D["payment.go"]
  B --> G["internal/auth/oauth.go"]
  C --> H["internal/requestflag"]
  D --> H
  B --> J["updatecheck.go"]
```

## Trying it
```bash
curl -sSf https://cli.mercury.com/install.sh | sh
nix run github:MercuryTechnologies/mercury-cli -- accounts list
mercury login
mercury accounts list
```

## Cost and gotchas
Free (Apache-2.0), but requires a Mercury account; payments are real, use `--idempotency-key`.
`--debug` logs the HTTP requests; the update check can be disabled with `MERCURY_NO_UPDATE_CHECK=1`.

## What it is not
Mercury is not an FDIC-insured bank: services come from partners.
Without a Mercury account, the tool is of no use.

## Alternatives
None named in the README.

## For you
Skip, unless your company uses Mercury; giving an agent access to payments would require strict safeguards.
