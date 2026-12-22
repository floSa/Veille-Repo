# steipete/imsg

> **macOS CLI** to read, follow and send iMessage and SMS from scripts or agents.

## The problem
Messages offers no simple programmable interface for scripts and agents.

## What it actually does
Reads the `chat.db` database read-only and follows new messages.
Sends through AppleScript automation of Messages.app.
Outputs NDJSON and offers a JSON-RPC API over standard input.

## How it is wired
```mermaid
flowchart TD
  U(("Script ou agent")) -.-> RPC["RPCServer.swift"]
  RPC --> ST["MessageStore.swift"]
  ST -.-> DB[("chat.db")]
  RPC --> SND["MessageSender.swift"]
  SND -.-> APP["Messages.app"]
  RPC --> BR["IMsgBridgeClient.swift"]
```

## Trying it
```bash
brew install steipete/tap/imsg
imsg chats --limit 3
imsg history --chat-id 42 --limit 10
```

## Cost and gotchas
macOS 14 or later, full disk access and automation permission.
Advanced features require disabling SIP and inject a module into Messages.

## What it is not
The Linux version only reads a copied database, with no sending.
It is not an official Apple API.

## Alternatives
None mentioned in the README.

## For you
Watch if you plug an agent into your Mac messaging, sticking to the features that do not touch SIP.
