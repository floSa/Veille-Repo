# AChep/keyguard-app

> An **unofficial client for Bitwarden and KeePass vaults**, on Android and desktop.

## The problem
The official client does not cover every need for search, auditing or multiple accounts.

## What it actually does
Autofill, passkeys, offline work, detection of leaked or reused passwords.
SSH and GPG agents, environment variables on desktop, built-in CLI and MCP server.

## How it is wired
```mermaid
flowchart TD
  AA["androidApp"] --> CO["common/src"]
  DA["desktopApp"] --> CO
  CO --> UT["util/ crypto, kdbx"]
  CO --> FE["feature/"]
  UT --> TR["thirdParty/rust"]
  DA --> CA["commonAgent"]
```

## Trying it
```bash
brew install --cask keyguard
yay -S keyguard-bin
winget install --id ArtemChepurnyi.Keyguard
```

## Cost and gotchas
Some features, including adding and editing, require a premium licence, one-off or by subscription. Code licence to check.

## What it is not
Not a Bitwarden Inc. product; no browser extension or iOS app published.

## Alternatives
None named in the README.

## For you
Interesting for the SSH agents and development secrets, but entrusting a vault to a third-party client is a decision to take after review.
