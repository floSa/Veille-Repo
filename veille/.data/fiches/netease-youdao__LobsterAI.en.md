# netease-youdao/LobsterAI

> Open-source desktop agent that runs tasks on your computer, controllable from iOS, Android and HarmonyOS.

## The problem
An assistant that stops at an answer does not read your files, does not edit your Office documents and cannot be driven remotely.

## What it actually does
An Electron application (macOS, Windows) built around the embedded DeepSeek Harness runtime: long sessions with permission presets, built-in browser, editing of Word, Excel and PowerPoint, MCP connectors, SQLite scheduler and messaging channels (WeChat, Feishu, Telegram, Discord…). Native mobile apps from the same repository act as a remote control and approval device.

## How it is wired
```mermaid
flowchart LR
  MOB["Apps iOS / Android / HarmonyOS"] -->|"HTTPS + WebSocket"| MAIN["Processus principal Electron"]
  UI["Renderer React"] <--> MAIN
  MAIN <--> DSH["Runtime DSH (dsh-bundles)"]
  DSH --> MOD["Modèles : intégrés, clés perso, locaux"]
  DSH --> TOOLS["Fichiers, shell, MCP, navigateur, Office"]
  IM["Canaux IM"] <--> DSH
```

## Trying it
```bash
git clone https://github.com/netease-youdao/LobsterAI.git
cd LobsterAI
npm install
npm run electron:dev
```

## Cost and gotchas
Built-in models after login, or your own keys or local models (Ollama, LM Studio). Build: Node.js 24.22.3 or later, exactly npm 11.17. Device discovery and remote desktop require an authenticated backend.

## What it is not
Not a simple chat client: it runs commands and acts on your files under permissions. Upstream telemetry is disabled according to the README, to be verified.

## Alternatives
No alternative named in the README.

## For you
Worth watching: a complete agent stack to study, but the scope is broad and oriented toward office work rather than data.
