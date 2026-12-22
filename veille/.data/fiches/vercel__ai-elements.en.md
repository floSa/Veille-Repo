# vercel/ai-elements

> **React components** for AI conversational interfaces, built on shadcn/ui, for Next.js developers.

## The problem
Rebuilding the message bubbles, code blocks and reasoning displays of an AI chat for every project.

## What it actually does
A CLI copies components (conversation, message, code block, input) into your project, where you can modify them.
It detects the package manager, reads a remote registry and relies on the shadcn/ui CLI.
The project is moving under shadcn/ui and is due to be deprecated at the end of November 2026, a date already past.

## How it is wired
```mermaid
flowchart TD
  SH["shadcn-ui button.tsx"] --> EL["elements message.tsx"]
  EL --> PI["prompt-input.tsx"]
  EL --> EX["examples chatbot.tsx"]
  EL --> REG["api/registry/component/route.ts"]
  CLI["packages/cli/index.js"] --> REG
  EX --> CHAT["api/chat/route.ts"]
```

## Trying it
```bash
npx shadcn@latest init
npx ai-elements@latest
npx ai-elements@latest add message
```

## Cost and gotchas
Free, but requires Node 18, Next.js with AI SDK, shadcn/ui and Tailwind with CSS variables.
The Vercel AI Gateway key is recommended, and model usage is at your expense.

## What it is not
Not a chat backend or a model SDK: interface only.
Not the version with a future: new projects should take the shadcn/ui one.

## Alternatives
- shadcn-ui/ui: takes over AI Elements and replaces it, to be chosen for any new project.

## For you
Skip: the repository is at an announced end of life, go straight to the shadcn/ui version.
