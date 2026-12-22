# nolly-studio/cult-ui

> **Animated React components** to copy into a shadcn/ui project, for front-end developers.

## The problem
The basic shadcn/ui components stay plain, and writing polished animations yourself takes time.
You want to get the code, not depend on an opaque package.

## What it actually does
More than 150 animated components distributed as items of a shadcn registry: the CLI copies the source into the project.
They rely on Tailwind CSS v4, shadcn theme tokens and, for most, Motion.
The `apps/www` site contains the components and their documentation, with `llms.txt` and `.md` pages for agents.
The repository is a pnpm monorepo driven by Turborepo.

## How it is wired
```mermaid
flowchart TD
  pkg["package.json et pnpm-workspace.yaml"] --> turbo["turbo.json"]
  turbo --> www["apps/www : composants et docs"]
  tw["tailwind.config.cjs"] --> www
  cs[".changeset config.json"] --> www
  agents[".agents skills"] --> www
  husky[".husky commit-msg"] --> pkg
```

## Trying it
```bash
npx shadcn@latest add https://www.cult-ui.com/r/shift-card.json
npx shadcn@latest add @cult-ui/shift-card
```

## Cost and gotchas
Free components; the complete AI applications are a separate product (AI SDK Agents) that funds the project.
Each component has its own dependencies, and the copied code becomes yours to maintain.

## What it is not
It is not an npm package you update in one go: fixes do not follow by themselves.
Nor is it an AI library, despite the offers highlighted in the README.

## Alternatives
No alternative named in the README.

## For you
Skip it unless you are building a React interface for an AI demo: it is front-end dressing, with no data or MLOps value.
