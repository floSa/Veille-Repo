# ardia-browser/ardia

> macOS browser built on Chromium, inspired by Dia and Arc, for those who want a sidebar and built-in uBlock.

## The problem
Mainstream browsers impose their toolbar, their Google services and their telemetry pings. Moving away from Arc or Dia means losing the ergonomics.

## What it actually does
A real Chromium (Chrome's framework, patched) driven by a native interface written in Rust on GPUI. Address bar in the sidebar, two to three panes per window, separate profiles, built-in uBlock Origin, Google services removed. Sync goes through your iCloud Drive, encrypted.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart TD
  A[ardia-app] --> B[ardia-ui]
  A --> C[ardia-state]
  A --> D[ardia-engine]
  D --> E[ArdiaCore Chromium patché]
  A --> F[core-rs sync import maj]
```

## Trying it
```bash
brew install ardia-browser/tap/ardia
brew install ardia-browser/tap/ardia@nightly
nix run github:ardia-browser/ardia
```

## Cost and gotchas
Free. macOS 14+ version, mostly Apple Silicon; Windows, Linux, iPhone and Android are announced. Building yourself requires Xcode 26+, Rust, Node 24 and pnpm; passkeys and saved cards do not work on a build signed by someone else. Over 2,000 open issues.

## What it is not
Not a data tool nor an automation browser. No built-in AI: the README points to a CLI you plug in yourself. Netflix DRM and passkeys are partial.

## Alternatives
No alternative named as a repository in the README (Arc and Dia are products cited as models).

## For you
Ignore for your data / AI / MLOps work: it is a personal comfort browser, unrelated to the ML chain.
