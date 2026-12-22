# flizzywine/dsh-tavern

> **Agent-based role play** on DeepSeek Harness, compatible with SillyTavern cards.

## The problem
In SillyTavern, a single call has to write the text, update the variables and offer choices. Formatting breaks and everything gets regenerated.

## What it actually does
A foreground model writes the text, a background agent handles variables and candidates, with step-by-step retry. Memory consulted on demand in the full text. Card editing by conversation. Imports cards, lorebooks and presets.

## How it is wired
```mermaid
flowchart TD
  I["install.sh"] --> B["bin/"]
  B --> S["tavern-plugin/src"]
  S --> L["tavern-plugin/lib"]
  L --> PR["tavern-plugin/prompts"]
  PS["presets/tavern"] --> S
  PA["patches/"] --> S
```

## Trying it
```sh
curl -fsSL 'https://raw.githubusercontent.com/flizzywine/dsh-tavern/main/install.sh' -o /tmp/dsh-tavern-install.sh && DSH_TAVERN_HOST=cli sh /tmp/dsh-tavern-install.sh
dsh-tavern start
```

## Cost and gotchas
Node 22.19+, pnpm and a model key. The exposed port allows remote code execution: stay on `127.0.0.1` or a VPN. Do not install from npm. The announced speeds and cache rates come from the author.

## What it is not
Not an ordinary DSH plugin: the project heavily modifies its host. SillyTavern plugins do not install. Documentation in Chinese.

## Alternatives
- SillyTavern: wider ecosystem and third-party plugins.

## For you
Watch it for its two-agent architecture and on-demand memory, reusable ideas; the product is still a game.
