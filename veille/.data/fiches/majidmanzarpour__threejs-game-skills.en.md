# majidmanzarpour/threejs-game-skills

> Ten skills for Codex, Claude Code and Antigravity that build and verify Three.js games in the browser.

## The problem
An agent quickly delivers a 3D game prototype, but with no art direction, no visual tests and no proof that it runs.

## What it actually does
A director skill (`threejs-game-director`) that routes to specialists: gameplay, graphics, effects, interface, debugging, QA, and generation of models, images and sounds. It provides a Vite + TypeScript + Three.js skeleton, an effects kit, Playwright tests, a fixed-seed RNG and checks based on screenshots and canvas pixels.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart TD
  A[Agent] --> B[threejs-game-director]
  B --> C[gameplay-systems]
  B --> D[aaa-graphics et aaa-vfx]
  B --> E[game-ui-designer]
  B --> F[qa-release et debug-profiler]
  B --> G[Générateurs Tripo Gemini ElevenLabs]
```

## Trying it
```bash
npx skills add majidmanzarpour/threejs-game-skills --skill '*' -a claude-code -g -y
./install.sh --claude
bash ~/.claude/skills/threejs-game-director/scripts/probe_asset_credentials.sh
```

## Cost and gotchas
Free, no mandatory key. The Tripo, Gemini and ElevenLabs keys are optional and billed by those services if you generate assets. Node and Playwright for the checks.

## What it is not
It is not a game engine: it is a package of instructions for agents. No quantified proof of visual quality is given beyond the author's demos.

## Alternatives
No alternative cited in the README.

## For you
Ignore for your line of work: the domain is 3D web gaming; only the "director skill + verifiable proofs" structure is transferable.
