# MuFengDR/AstrBot-Bubble-Android-App

> **Android app** that turns a QQ account into a chatbot driven by an LLM.

## The problem
Hosting a QQ bot normally requires a server and the command line.

## What it actually does
Installs the NapCat and AstrBot components step by step, inside an embedded Ubuntu.
Connects several QQ and Telegram accounts, with a WebView console.
Plugs in model providers (OpenAI, Ollama, DeepSeek) and plugins.
The code executor is not available.

## How it is wired
```mermaid
flowchart TD
  M["lib/main.dart"] --> U["lib/ui"]
  U --> C["lib/core"]
  C --> P["flutter_pty"]
  U --> X["xterm.dart"]
  M --> A["android/app"]
```

## Trying it
No documented commands: install the APK from the Releases, install the components, scan the QR code and enter an API key.

## Cost and gotchas
Model key at your own expense. Default credentials `astrbot` to change right away.
Installing NapCat fails easily on a slow network. An automated QQ account risks being sanctioned (not addressed).

## What it is not
Not a local chat assistant nor an on-device model.
Documentation in Chinese, partly AI-generated according to the README.

## Alternatives
- AstrBot-Android-App: the original version this one derives from.
- AstrBot: the framework alone, for a Docker deployment on a server.

## For you
Skip: targeted at QQ; if a multi-platform bot interests you, look at AstrBot directly.
