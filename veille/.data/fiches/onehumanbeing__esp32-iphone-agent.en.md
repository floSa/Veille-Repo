# onehumanbeing/esp32-iphone-agent

> AI agent that drives a real iPhone through a $7 ESP32-S3 board, with no jailbreak and no computer.

## The problem
Automating a real iPhone usually requires a Mac, Xcode, developer mode and WebDriverAgent.

## What it actually does
The board receives the screen over AirPlay (the eyes) and acts as a USB or Bluetooth mouse and keyboard (the hands), with AssistiveTouch. The Manina AI app decodes the frames, runs a planner and an actor, recalibrates the pointer and records each run. An `esp32agent` MCP server lets Claude Code, Cursor or Codex drive the phone.

## How it is wired
```mermaid
flowchart LR
  IP["iPhone"] -->|"AirPlay"| ESP["ESP32-S3"]
  ESP -->|"USB / Bluetooth HID"| IP
  APP["App Manina AI (planner + actor)"] -->|"BLE"| ESP
  APP --> LLM["Modèle de vision (gratuit, Manina, compatible OpenAI)"]
```

## Trying it
```bash
claude mcp add esp32agent -- npx -y esp32agent mcp
npm i -g manina
npx @midscene/ios-esp32
```

## Cost and gotchas
Seeed XIAO ESP32S3 board (about $7) to buy. The shared free AI line is sometimes saturated (503); the Locate API costs $0.0003 per call. Manina-4B-HD weights are under a non-commercial research license. Stream limited to 480×1040, 5 frames per second.

## What it is not
Not a solution without hardware or without an account: the app and the free model depend on the Manina service. The control code is MIT, not the model weights.

## Alternatives
boboabw/phone-agent: closest approach according to the README, without built-in AirPlay eyes. VersaiOS: requires a computer.

## For you
Worth watching: an original demonstration of a mobile agent without jailbreak, useful for interface testing, but dependent on a third-party service.
