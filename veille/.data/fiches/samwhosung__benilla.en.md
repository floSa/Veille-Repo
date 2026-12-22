# samwhosung/benilla

> **World of Warcraft 1.12.1 client** rewritten in Rust with Bevy, for compatible servers.

## The problem
The original client is closed-source, so it cannot be studied or modified.

## What it actually does
Reads the data from your 1.12.1 installation and speaks the original protocol to a server. The formats, networking and Lua interface engine are rewritten. Common addons work. No game assets are provided.

## How it is wired
```mermaid
flowchart TD
  APP["benilla-app"] --> UI["benilla-ui"]
  APP --> PROTO["benilla-protocol"]
  APP --> WORLD["benilla-world"]
  WORLD --> FMT["benilla-formats"]
  UI --> FMT
  APP --> KIRA["third_party/kira"]
```

## Trying it
```bash
WOW_DATA=/path/to/WoW/Data cargo run --release -p benilla
```

## Cost and gotchas
You need Rust, a C compiler, your own 1.12.1 client and a 1.12.1 server. A server enforcing Warden disconnects the session. No prebuilt binary.

## What it is not
Neither a server nor a client for other versions of the game. The Apache license covers this code, not Blizzard's data.

## Alternatives
None cited in the README.

## For you
Skip for your job; only an interest in Rust and Bevy architecture would justify reading it.
