# vadimdemedes/ink

> **React renderer** for building command-line interfaces.

## The problem
Managing a terminal's layout, colours and updates by hand quickly becomes fragile.

## What it actually does
`<Text>` and `<Box>` components with Flexbox layout through Yoga.
Hooks for keyboard, focus, window size and animation.
The README cites Claude Code, Gemini CLI and GitHub Copilot CLI among the users.

## How it is wired
```mermaid
flowchart TD
  R["render.ts"] --> I["ink.tsx"]
  I --> RC["reconciler.ts"]
  RC --> D["dom.ts"]
  D --> O["render-node-to-output.ts"]
  O --> L["log-update.ts"]
  IP["input-parser.ts"] --> H["use-input.ts"]
```

## Trying it
```bash
npm install ink react
npx create-ink-app my-ink-cli
```

## Cost and gotchas
Free. Requires Node and Babel for JSX. The README documents the upcoming version, not necessarily the one published on npm.

## What it is not
Not usable from Python. All text must be inside a `<Text>`, and fully AI-generated PRs are refused.

## Alternatives
None named in the README.

## For you
Worth watching: the cited reference for agent CLIs, to keep in mind if you write an agentic tool in TypeScript.
