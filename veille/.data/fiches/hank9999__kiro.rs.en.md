# hank9999/kiro.rs

> **Rust proxy** that exposes an Anthropic API on top of a Kiro account, for developers.

## The problem
Kiro credentials cannot be used directly with clients that speak the Anthropic API, such as Claude Code.

## What it actually does
Converts Anthropic requests into Kiro requests, decodes the binary stream and returns it as SSE. Refreshes OAuth tokens, handles multiple accounts with failover or load spreading, per-account proxies and an admin interface.

## How it is wired
```mermaid
flowchart TD
  A["router.rs"] --> B["handlers.rs"]
  B --> C["converter.rs"]
  C --> D["provider.rs"]
  D --> E["token_manager.rs"]
  D --> F["parser/decoder.rs"]
  F --> G["stream.rs"]
  H["admin-ui"] --> I["admin/router.rs"]
```

## Trying it
After creating `config.json` and `credentials.json`:
```bash
cd admin-ui && pnpm install && pnpm build
cargo build --release
./target/release/kiro-rs
docker-compose up
```

## Cost and gotchas
You need Kiro tokens extracted from the IDE, to be protected. Account rotation and fingerprint masking may breach the provider's terms and lead to suspension. Sessions stuck writing files are reported.

## What it is not
Not official access: the project states it is unrelated to AWS, Kiro or Anthropic, reserved for research and at your own risk. The input token count is only estimated on `/v1`.

## Alternatives
- kiro2api: a project from which part of the logic is inspired.
- proxycast: another reference cited by the author.

## For you
Ignore: diverting a subscription through an unofficial proxy is fragile and risky, prefer the official API.
