# injaneity/pi-computer-use

> **Extension** for the Pi agent that lets it drive desktop applications.

## The problem
An agent can do nothing with software that has neither an API nor a command line.
The only interface available is then the screen.

## What it actually does
Gives the agent tools to list windows, observe, search for a button, click, type and wait.
Observations are immutable and tied to a state; `act_ui` verifies the effect and returns a diff.
One backend per system talks to a native bridge in Swift (macOS) or Rust (Windows, Linux).

## How it is wired
```mermaid
flowchart TD
  A["extensions/computer-use.ts"] --> B["src/runtime.ts"]
  B --> D["src/actions.ts"]
  B --> E["src/state.ts"]
  D --> I["src/platform/index.ts"]
  I --> J["platform/macos/backend.ts"]
  I --> L["platform/linux/backend.ts"]
  J --> M["native/macos/bridge.swift"]
```

## Trying it
```bash
pi install npm:@injaneity/pi-computer-use
```

## Cost and gotchas
The extension is free; the model used by Pi is at your expense. macOS 14 minimum, with Accessibility and Screen Recording access.
On native Wayland, only semantic actions work; WSL is not documented.

## What it is not
Does not replace an API or an MCP server when they exist.
Only works with the Pi agent. An agent that clicks on your desktop acts with your permissions.

## Alternatives
None named in the README.

## For you
Worth watching: the design (states, action verification) is instructive for anyone building agents, but direct interest assumes you use Pi.
