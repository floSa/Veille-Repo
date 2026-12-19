# freestylefly/WeChatBridge

> App that sends selected WeChat conversations to an AI agent, Obsidian or a folder.

## The problem
WeChat's "forward to other apps" menu only shows applications with a share extension; most AI agents are not among them.

## What it actually does
Adds twelve share targets: Codex, Claude, Doubao, Obsidian, folder, clipboard, custom app. Pastes the chat archive with a scenario prompt. It does not read WeChat's database: it starts from the ZIP exported by WeChat 4.1.13 or later (macOS).

## How it is wired
```mermaid
flowchart LR
  A["Chats WeChat"] --> B["Merge-forward"]
  B --> C["WeChatBridge"]
  C --> D["AI Agent"]
  C --> E["Obsidian / dossier"]
  C --> F["Presse-papiers"]
  C --> G["App personnalisée"]
```

## Trying it
```bash
git clone https://github.com/freestylefly/WeChatBridge.git
cd WeChatBridge/macos
swift test
CONFIG=release Scripts/make-app.sh
Scripts/install-dev-build.sh
```

## Cost and gotchas
Free. Binaries are distributed via Lanzou with an extraction password. Source build: Xcode 16 and Swift 6. Screen recording and accessibility permissions are requested. Sponsors appear in the README.

## What it is not
Not a WeChat client or a bot. It only works with the forwarding feature of recent WeChat; macOS is the main platform (Windows, Android and iOS beta exist).

## Alternatives
No alternative named in the README (the project derives from Dukou).

## For you
Ignore: only useful if you live in WeChat and want to summarize groups, which is outside your data/MLOps scope.
