# windy10v10ai/game

> **A custom PvE game** for Dota 2, developed in TypeScript with AI agents.

## The problem
Developing a Dota 2 mode in raw Lua is fragile and slow.

## What it actually does
TypeScript compiled to Lua for the logic, React for the interface, shared types.
The README describes a workflow where the AI writes, tests in game, opens and reviews PRs; the human decides and plays.
Rules and skills in `.claude/` and `AGENTS.md`, one `CLAUDE.md` per layer.

## How it is wired
```mermaid
flowchart TD
CO["src/common"] --> VS["src/vscripts"]
CO --> PAN["src/panorama"]
VS --> G["game/scripts"]
PAN --> CP["content/panorama"]
CP --> G
CLA[".claude/skills"] --> VS
```

## Trying it
```bash
npm install
npm run start
```

## Cost and gotchas
Windows 10/11, Dota 2 and Workshop Tools, Node 24; repository on the same partition as Dota 2.
GPL-3.0; the optional AI agents have their own cost.

## What it is not
Not an agent framework or a learning bot.

## Alternatives
- ModDota TypeScriptAddonTemplate: the starter template the project comes from, barer.

## For you
Worth watching for its agent rules and skills on a real project; the game itself brings you nothing.
