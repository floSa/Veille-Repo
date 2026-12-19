# Mangi-11/Eta

> System AI assistant for Android 14+: a mobile agent that reads your data and acts inside applications.

## The problem
Assistants preinstalled by manufacturers are closed, tied to their model and scenarios, while third-party mobile agents remain isolated apps.

## What it actually does
An Android app that becomes the default assistant (long press on the power button). Personal context: notifications, SMS, calls, photos, health, clipboard, and Xiaobu memory on ColorOS. Native actions (calendar, alarms, settings) and GUI via accessibility, with a background virtual screen on a rooted or LSPosed device. Agent runtime with sub-agents, scheduled tasks, PTY terminal, Linux PRoot, image generation, MCP, skills, SillyTavern characters. Interface and README in Chinese.

## How it is wired
Simplified diagram based on the sheet, no diagram supplied.
```mermaid
flowchart TD
  A[Bouton alimentation] --> B[Assistant Eta]
  B --> C[Agent Runtime et sous-agents]
  C --> D[Fournisseur de modèle BYOK]
  C --> E[Outils système et contexte]
  C --> F[Écran virtuel Root LSPosed]
  C --> G[Linux PRoot et MCP]
```

## Trying it
No command is documented: download the APK from the Releases, add an API key (or a Codex or Grok subscription) in "Models", then grant the permissions.

## Cost and gotchas
Free, but models are at your expense and the context (images, notifications, tool results) goes to the chosen provider. The best features require root or LSPosed. External contributions are closed.

## What it is not
Not a manufacturer assistant: integration depends on specific ROMs (ColorOS, HyperOS). Not usable outside Android 14+.

## Alternatives
No alternative cited in the README (Pi Coding Agent and OmniBot are references).

## For you
Ignore: mobile agent highly dependent on Chinese ROMs, with deep access to private data, outside your data / AI / MLOps chain.
