# cupcakearmy/cryptgeon

> **Ephemeral note and file service** encrypted client-side, to host yourself.

## The problem
Sending a password or a secret by messaging leaves it lying around in the history.

## What it actually does
The note is encrypted in the browser or the CLI (XChaCha20-Poly1305), and the server does not see the key.
It expires after a number of views or a duration.
In-memory storage only (Valkey or Redis), web interface, CLI and Raycast extension.

## How it is wired
```mermaid
flowchart TD
  F["packages/frontend"] --> S["packages/shared"]
  C["packages/cli"] --> S
  F --> B["packages/backend Rust"]
  C --> B
  D["Dockerfile"] --> B
  DC["docker-compose.yaml"] --> D
  T["test/web"] --> F
```

## Trying it
```bash
npx cryptgeon send text "This is a secret note"
```
Self-hosting: `docker-compose.yml` with `valkey/valkey:7-alpine` and `cupcakearmy/cryptgeon:v3`.

## Cost and gotchas
Free; HTTPS mandatory. The default limit of 1 KiB must be raised for files. Notes disappear on restart.

## What it is not
Not a durable secrets vault. With several instances, the view count can be exceeded. The public demo remains a third party that you trust with the served code.

## Alternatives
No alternative repository; PrivNote is cited as inspiration.

## For you
Host it to share API keys within a team: small, simple and without persistence.
