# modstart-lib/linkandroid

> **Desktop application** for driving Android phones from a computer, with scripts and an API.

## The problem
Handling several devices through adb and scrcpy on the command line is tedious.

## What it actually does
USB or wireless connection, screen mirroring with control, screenshots, recording, files and applications.
Python scripts scheduled by cron across several devices.
REST API on port 53070 with a token, and command line.
Connection to many model providers to help write the scripts.

## How it is wired
```mermaid
flowchart TD
  UI["src/pages"] --> PRE["electron/preload"]
  PRE --> MAIN["electron/main"]
  MAIN --> ADB["mapi adb et scrcpy"]
  MAIN --> SCH["mapi/task/scheduler.ts"]
  SCH --> PY["env/task/lib/la"]
  CLI["cli/main.go"] --> API["mapi/httpserver"]
  API --> SCH
```

## Trying it
```bash
git clone https://github.com/modstart-lib/linkandroid.git
cd linkandroid
npm install
npm run dev
```

## Cost and gotchas
Free. The AI features require your own API key, unless you use a local Ollama model.
Development is only tested with Node 20, and the documentation is in Chinese.

## What it is not
It is not a mobile testing framework with documented assertions.
It is not usable without an Android device with debugging enabled.

## Alternatives
None named in the README, which cites scrcpy as the underlying engine.

## For you
Watch for automating tests on real phones, for example testing an embedded model.
