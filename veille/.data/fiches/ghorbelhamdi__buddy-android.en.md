# ghorbelhamdi/buddy-android

> Android chat bubble that lets Claude Code, Codex, OpenCode or other agents use your phone.

## The problem
Coding agents cannot act inside your phone's apps without a PC, adb or root.

## What it actually does
Android app with an accessibility service. The agent runs in a small Linux (Alpine via proot) inside the app, and drives the screen through a local MCP server: read, tap, type. Asks for confirmation before sending, buying or deleting. Background mode, agent teams, local models (Gemma, Qwen).

## How it is wired
Mermaid based on the README diagram, simplified.

```mermaid
flowchart LR
    B["App Buddy"] --> L["Linux Alpine proot"]
    L --> G["claude codex opencode pi"]
    G --> M["MCP 127.0.0.1"]
    M --> S["Service d'accessibilité"]
    S --> P["Applis du téléphone"]
```

## Trying it
```bash
git clone --recurse-submodules https://github.com/ghorbelhamdi/buddy-android.git
./gradlew assembleRelease
./build.sh
```

## Cost and gotchas
Buddy is free; the agent consumes your subscription (Claude, ChatGPT, Google, GitHub) or OpenCode's free models. Android 11 minimum, 64-bit. Google Play rejected the app; install via APK or F-Droid.

## What it is not
Not for iPhone. Small local models fail on long tasks. The main risk is prompt injection through messages or pages.

## Alternatives
No alternative named in the README.

## For you
Worth watching: a concrete demonstration of agents on mobile via MCP, but the accessibility service is a real security risk.
