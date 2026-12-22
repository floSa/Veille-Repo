# genkit-ai/genkit-dart

> **AI SDK in Dart for generation, tools and agents, aimed at Dart and Flutter developers.**

## The problem
Dart applications lack a single interface to model providers.

## What it actually does
`genkit` provides flows, prompts, structured output, tools and agents.
Plugins connect Google, Vertex, Anthropic, OpenAI, Chrome and MCP.
OpenTelemetry traces and HTTP serving via Shelf.

## How it is wired
```mermaid
flowchart TD
  O["genkit_openai"] --> G["packages/genkit"]
  GG["genkit_google_genai"] --> G
  MC["genkit_mcp"] --> G
  AG["testapps/agents"] --> G
  ME["melos.yaml"] --> G
  T["check_plugin_exports.dart"] --> O
```

## Trying it
```bash
npx skills add genkit-ai/skills --skill developing-genkit-dart
```
This command installs a helper for coding agents, not the SDK.

## Cost and gotchas
Provider calls are billed on your keys.
The 0.x packages and experimental APIs may change in a minor version; no licence declared in the catalog.

## What it is not
Not a model provider.
Not for Python: JS, Go and Python skills are in another repository.

## Alternatives
- genkit-ai/skills: covers Genkit in JS/TS, Go and Python.

## For you
Watch only if you are integrating AI into a Flutter application, and after checking the licence.
