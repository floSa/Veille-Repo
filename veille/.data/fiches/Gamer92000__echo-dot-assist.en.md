# Gamer92000/echo-dot-assist

> Replaces Alexa on an old Echo with a Home Assistant voice satellite that never talks to Amazon.

## The problem
An old Echo depends on Amazon's cloud for every voice command.

## What it actually does
Keeps Amazon's microphone processing and wake word. Installs `hassmic`, a daemon that Home Assistant discovers as an ESPHome device, with no YAML or add-on. Firewall against Amazon, signed updates, a settings page on port 28931, Wyoming mode possible.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart LR
  A["Echo (micro + wake word)"] --> B["hassmic"]
  B --> C["Home Assistant Assist"]
  B --> D["Music Assistant"]
  E["scripts/setup.sh"] --> B
```

## Trying it
```bash
scripts/setup.sh
scripts/ota-push.sh <adresse>
scripts/install-system.sh --uninstall
```

## Cost and gotchas
You need a physical Linux PC (no VM or WSL), adb, fastboot and USB access, sometimes soldering. The installation unlocks the bootloader and may brick the Echo. Home Assistant 2026.8 or newer. The README itself says: AI-written code, not audited.

## What it is not
Not a pure software application: it is a hardware and system modification. Only works on supported Echo models.

## Alternatives
No alternative named in the README (it cites gamer-firebreak as the unlock source).

## For you
Ignore: risky hardware tinkering, unrelated to data or MLOps, unless you already run a home with Home Assistant.
