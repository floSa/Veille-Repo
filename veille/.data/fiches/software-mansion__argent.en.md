# software-mansion/argent

> Tool that gives an AI assistant control of simulators, emulators and Electron applications.

## The problem
A coding agent does not see the application it is modifying and can neither touch the screen nor profile it.

## What it actually does
It lets the agent tap, swipe and type on iOS, Android, TVs and Electron applications.
It records replayable flows, compares screenshots and profiles renders and CPU.
It reads logs, network and component trees.
It builds and launches React Native applications.

## How it is wired
```mermaid
flowchart TD
  inst["argent-installer"] --> cli["argent-cli"]
  cli --> srv["tool-server"]
  mcp["server.json"] --> srv
  srv --> tel["telemetry"]
  e2e["scripts/e2e-full"] --> srv
```

## Trying it
```bash
npx @swmansion/argent@latest init
argent telemetry disable
```

## Cost and gotchas
Free under Apache-2.0; telemetry is on by default. You need the simulators or devices, and an assistant that may be paid.

## What it is not
Not an autonomous agent or an emulator.
Useful only if you develop mobile, TV or Electron interfaces.

## Alternatives
None named in the README.

## For you
Watch: a good example of agent tooling with visual verification, but mainly useful for mobile development.
