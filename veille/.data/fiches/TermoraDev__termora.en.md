# TermoraDev/termora

> Desktop terminal and SSH client with SFTP transfers, for administering servers.

## The problem
Managing several servers forces you to juggle a terminal, an SFTP client and a key manager.

## What it actually does
It brings together a terminal, tree-based host management, keys, X11 forwarding and SFTP files with direct server-to-server copy. It shows system information and Nvidia GPU usage. Plugins add S3, SMB, WebDAV and settings sync.

## How it is wired
```mermaid
flowchart TD
  BG["build.gradle.kts"] --> M["src/main"]
  C["plugins/common.gradle.kts"] --> S["plugins/sync"]
  C --> SM["plugins/smb"]
  S --> M
  SM --> M
```

## Trying it
```bash
brew install --cask termora
winget install termora
./gradlew :run
```

## Cost and gotchas
Free to download, with no license detected. Sync sends settings to Gist or WebDAV: check what leaves.

## What it is not
No mobile app to date. XTerm emulation is only partial.

## Alternatives
None named in the README.

## For you
Worth watching: GPU monitoring on remote servers is useful, but clarify the license before entrusting it with keys.
