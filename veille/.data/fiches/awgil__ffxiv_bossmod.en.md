# awgil/ffxiv_bossmod

> **FFXIV plugin with boss radar, automatic rotation and AI movement.**

## The problem
Boss fights require recognizing attacks, positioning yourself and chaining skills at the right time.

## What it actually does
Shows a mini-map with positions and areas of effect, announces mechanics, runs rotations, schedules cooldowns and moves the character to safe zones. Each fight has its module; modules can be disabled one by one.

## How it is wired
```mermaid
flowchart TD
  CORE["BossMod/"] --> BM["BossModule AIHints"]
  COMP["Components/"] --> MODS["BossMod.Modules/"]
  BM --> MODS
  BM --> AR["BossMod.Autorotation/"]
  AR --> AQ["ActionQueue/"]
  CORE --> REP["Replay/"]
```

## Trying it
No shell command documented: add `https://puni.sh/api/repository/veyn` to the Dalamud repositories, install Boss Mod, then `/vbm` in the game.

## Cost and gotchas
FFXIV account and Dalamud. Automating the game likely exposes you to a sanction from the publisher; the README does not mention it.

## What it is not
It is not an official tool. The AI follows per-fight rules, it is not a trained model.

## Alternatives
None named: AutoDuty complements it, without replacing it.

## For you
Skip, as this is online game automation, with an account risk and no data value.
