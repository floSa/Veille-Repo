# heroui-inc/heroui

> **Library** of React components with separate styles, documentation and guides for AI assistants.

## The problem
Building a consistent React interface from scratch takes a long time.

## What it actually does
The README is limited to the path `packages/react/README.md`.
Based on the file tree: `packages/react` and `packages/styles` form the library.
Storybook and `apps/docs` show the components; `skills` and `prompts` folders guide AI assistants.

## How it is wired
```mermaid
flowchart TD
  S["packages/styles"] --> R["packages/react"]
  R --> SB["packages/storybook"]
  R --> D["apps/docs"]
  P["prompts"] --> K["skills/heroui-react"]
  K --> D
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free under Apache-2.0 according to the catalog. Assumes React and Node.

## What it is not
The README describes neither the components nor the installation: judge from the documentation site.
Not usable outside React.

## Alternatives
None named in the README.

## For you
Watch only if you write AI-assisted React interfaces; the sheet lacks material to decide.
