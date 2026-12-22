# nook-browser/Nook

> **Minimalist macOS browser** with a sidebar, for those who prefer vertical tabs.

## The problem
Horizontal tab bars overflow quickly and the browser chrome takes space away from content.

## What it actually does
A WebKit browser in Swift with vertical tabs, spaces, content blocking, extensions, site tweaks and a command palette. It also offers an AI chat, local tab sorting (MLX) and an MCP server to drive the application from a coding agent.

## How it is wired
```mermaid
flowchart TD
  A["NookApp.swift"] --> B["BrowserManager.swift"]
  B --> C["TabsController.swift"]
  C --> D["TabStore.swift"]
  C --> E["PageSession.swift"]
  E --> F["ContentBlockerManager.swift"]
  B -.-> G["AIManager"]
  H["DevMCPServer"] -.-> B
```

## Trying it
```bash
git clone https://github.com/nook-browser/Nook.git
cd Nook
open Nook.xcodeproj
```

## Cost and gotchas
Apple Silicon only, macOS 15.6 and Xcode 26 to build, with your own signing team. The on-device AI features require macOS 26 and Apple Intelligence. Development resumed in September 2026 under a new maintainer.

## What it is not
Not cross-platform: no Windows, Linux or Intel. The iOS port is only planned. The recent restart calls for checking the pace of security fixes.

## Alternatives
None cited in the README.

## For you
Skip it: one more Mac browser, unless you are curious about the MCP control server, which mainly serves the development of the application.
