# MetaMask/metamask-mobile

> **Mobile Ethereum wallet** in React Native, giving access to blockchain-based sites.

## The problem
Using Ethereum applications from a phone requires managing keys and network connections.

## What it actually does
Interface in `app/components`, backed by a design system.
Logic and state in `app/core` and `app/store`, native `android` and `ios` shells.
An injected bridge connects dApps to the wallet.
The repository includes E2E tests, translations, Storybook and skill synchronization for AI agents.

## How it is wired
```mermaid
flowchart TD
  comp["app/components"] --> lib["app/component-library"]
  comp --> core["app/core"]
  core --> store["app/store"]
  core --> andr["android/app"]
  core --> ios["ios/MetaMask"]
  comp --> inpage["scripts/inpage-bridge"]
  tests["tests/"] --> comp
```

## Trying it
```bash
git clone git@github.com:MetaMask/metamask-mobile.git && \
cd metamask-mobile
yarn setup:expo
yarn watch
```

## Cost and gotchas
An Infura project ID is required, as well as a personal Firebase project for external contributors.
Node, yarn v4 and watchman; the native build also requires specific Ruby versions.

## What it is not
Not an SDK for building your dApps: the developer documentation is elsewhere.
The license is not recognized by GitHub: read it before any reuse.

## Alternatives
No alternative named in the README.

## For you
Skip it for a data / AI / MLOps profile; only the use of skills shared between coding agents deserves a look.
