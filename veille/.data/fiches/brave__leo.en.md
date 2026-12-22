# brave/leo

> **Brave's design system** (tokens, components, icons) to build its interfaces.

## The problem
Without a common source, colors, typography and components diverge between web, Android, iOS and native code.

## What it actually does
Transforms JSON tokens exported from Figma, via Style Dictionary, into CSS variables, Tailwind configuration, C++ (Skia), Java and Swift. The Svelte components are packaged as web components and React wrappers. The light or dark theme follows the system preference or the `data-theme` attribute.

## How it is wired
```mermaid
flowchart TD
  JSON["universal.tokens.json"] --> TT["transformTokens.ts"]
  TT --> OUT["build"]
  COMP["src/components"] --> SW["svelte-react.ts"]
  SW --> GEN["gen-react-bindings"]
  GEN --> OUT
  SB[".storybook"] --> COMP
```

## Trying it
```bash
pnpm run transform-tokens
```
The transformation also runs at install time, including when the package is a dependency.

## Cost and gotchas
Free. The components require the CSS variables on the page; using the tokens with Figma goes through the Design Tokens plugin.

## What it is not
It is not a neutral component library: it is designed for Brave's surfaces. The MPL-2.0 license requires sharing modified files.

## Alternatives
No alternative named in the README.

## For you
Skip unless you contribute to Brave: for a data project interface, a general-purpose library will fit better; the token pipeline remains a good example.
