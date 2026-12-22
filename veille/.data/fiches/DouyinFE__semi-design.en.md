# DouyinFE/semi-design

> Douyin's **React design system**, with themes and a Figma bridge.

## The problem
Building consistent screens and keeping mockups and code aligned takes time.

## What it actually does
Provides more than 80 React components in TypeScript, with announced accessibility and internationalisation.
The logic is separated into `semi-foundation`.
Themes are set through design tokens.
A Figma plugin turns mockups into code.

## How it is wired
```mermaid
flowchart TD
  ui["semi-ui"] --> found["semi-foundation"]
  ui --> icons["semi-icons"]
  site["src/templates"] --> ui
  content["content"] --> site
  cy["cypress/e2e"] --> ui
  mcp["ecosystem/semi-mcp"] --> ui
```

## Trying it
```bash
npm install @douyinfe/semi-ui
```

## Cost and gotchas
Free for the library; licence to be confirmed. The DSM and design-to-code services are separate tools whose terms the README does not give.

## What it is not
Not a ready-made data dashboard tool.
React only.

## Alternatives
None cited in the README.

## For you
Skip it: useful to a front-end developer, but a model demo is quicker to build with a Python tool.
