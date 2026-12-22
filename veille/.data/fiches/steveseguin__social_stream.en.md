# steveseguin/social_stream

> **Live chat aggregator** with OBS overlays, for multiplatform streamers.

## The problem
Streaming on several platforms scatters messages across as many windows.
Showing them on screen needs one tool per service.

## What it actually does
Scripts capture chat from YouTube, Twitch, TikTok, Kick and others, and gather it into a single dashboard.
You filter, highlight messages, show alerts and have the chat read by text-to-speech.
It automates actions and connects to AI services or Ollama.

## How it is wired
```mermaid
flowchart TD
  SRC["sources/"] --> BG["background.js"]
  WS["sources/websocket"] --> BG
  BG --> CORE["overlays/core.js"]
  TH["themes"] --> OV["overlays/templates"]
  CORE --> OV
  BG --> AI["ai.js"]
  AI --> TTS["thirdparty/piper"]
```

## Trying it
```bash
bash scripts/validate-configs.sh
git config core.hooksPath .githooks
```
Development commands; usage goes through the desktop application or the extension to download.

## Cost and gotchas
Free, but some external AI and voices require an account or a paid API. Treat the session ID as a secret. Uninstalling an unpacked extension erases its settings.

## What it is not
Not streaming software: it complements OBS or Streamlabs.
Capture depends on each platform's pages and its coverage varies. The desktop application is in another repository, `steveseguin/ssn_app`.

## Alternatives
None mentioned in the README.

## For you
Skip unless you stream live, as its AI integration remains incidental to streaming.
