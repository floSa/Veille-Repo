# opentiny/tiny-engine

> **Low-code engine** for building your own visual web-application creation platform.

## The problem
Building a visual interface editor from scratch requires a canvas, panels and a code generator.

## What it actually does
Assembles canvas, plugins, toolbars and property panels into an editor.
Generates deployable source code with no dependency on the engine.
Accepts third-party components and extensions, and integrates LLM features.
A mock server serves as a local backend; a Java backend exists separately.

## How it is wired
```mermaid
flowchart TD
  DEMO["designer-demo"] --> CAN["packages/canvas"]
  DEMO --> PLG["packages/plugins"]
  DEMO --> SET["packages/settings"]
  PLG --> CAN
  SET --> CAN
  CAN --> GEN["packages/vue-generator"]
  DEMO --> MOCK["mockServer"]
```

## Trying it
```bash
npm install -g pnpm
npx @opentiny/tiny-engine-cli@latest create-platform <name>
cd <name>
pnpm install
pnpm dev
```

## Cost and gotchas
Node 18 and pnpm 9 or later. The mock server only covers the basics: the full backend is in Java.
Configuration of the LLM features is not documented in the README.

## What it is not
It is not a low-code application ready for end users, but a foundation for building one.

## Alternatives
None named in the README.

## For you
Worth watching if you need to provide a business UI builder, otherwise too Vue front-end oriented.
