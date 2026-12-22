# huggingface/chat-macOS

> Native macOS **chat client** for open language models, from Hugging Face.

## The problem
Going through the browser to query a model breaks the desktop workflow.

## What it actually does
SwiftUI application with conversations and assistants, global shortcut, updates via `appcast.xml` and a VSCode extension that provides the current code as context.

## How it is wired
```mermaid
flowchart TD
  A["HuggingChat_MacApp.swift"] --> B["AppDelegate.swift"]
  A --> C["Views"]
  C --> D["Models"]
  C --> E["Resources"]
  F["appcast.xml"] --> B
  G["Config.xcconfig"] --> A
```

## Trying it
```bash
brew install --cask huggingchat
git clone https://github.com/huggingface/chat-macOS.git
```

## Cost and gotchas
macOS 14 and Xcode 16 to build. Archived repository, no fixes since February 2025. The need for a Hugging Face account is not detailed in the README.

## What it is not
No longer a maintained product. Running models locally is not documented in the README.

## Alternatives
None cited in the README.

## For you
Ignore: archived, so nothing to adopt; useful only as an example of a SwiftUI client.
