# ViceVerse-cz/Serein

> **An unofficial native Discord client written in Rust, for desktop.**

## The problem
The official Discord client is built on a web stack, heavy on memory.
Some want a native client without telemetry.

## What it actually does
An egui and wgpu interface talking directly to Discord's gateway and REST API.
Messaging, voice, screen sharing, threads, server administration and extensions.
Tokens in the system keychain, unencrypted local SQLite cache.
Login through the official page in an ephemeral webview.

## How it is wired
```mermaid
flowchart TD
  D["apps/desktop"] --> UI["crates/ui"]
  UI --> CC["crates/client-core"]
  CC --> DP["crates/discord-protocol"]
  CC --> DV["crates/discord-voice"]
  UI --> PL["crates/platform"]
  PK["packaging"] --> D
```

## Trying it
```bash
brew tap ViceVerse-cz/serein
brew install --cask serein
cargo run --locked --features demo -- --demo
```

## Cost and gotchas
Automating an account outside the official API violates Discord's terms: risk of account suspension.
Building from source requires Rust, CMake and libclang.

## What it is not
It is neither a bot nor a client approved by Discord.
Native Linux screen capture and full IME remain unverified.

## Alternatives
None named in the README.

## For you
Skip for professional use, since the risk of losing the Discord account outweighs the resource gain.
