# crest-browser/Crest

> Apple **browser** that separates uses into isolated Spaces, for people juggling accounts.

## The problem
A single profile mixes work, personal and research: same cookies, same logins, same distractions.

## What it actually does
Each Space has its own cookies, history, tabs, credentials and settings.
On Mac, a modified Chromium engine by default or WebKit, with Chrome extensions and ad blocking.
Split View, link preview, local translation, optional iCloud sync.
The core is in NativeAOT-compiled C#, the Apple interfaces in SwiftUI; Windows is in alpha.

## How it is wired
```mermaid
flowchart TD
  M["CrestMac/App"] --> SH["CrestShared/Features"]
  MB["CrestMobile/App"] --> SH
  SH --> I["CrestShared/Infrastructure"]
  I --> C["CrestContracts"]
  W["CrestDesktop/ui"] --> C
  C --> K["CrestCore/src"]
  M --> CH["CrestEngines/Chromium"]
```

## Trying it
```bash
brew install --cask crest-browser
git clone https://github.com/crest-browser/Crest.git
cd Crest
mise trust && mise install
mise run bootstrap
```

## Cost and gotchas
macOS 15 or iOS 26.1 minimum. Compiling requires an Apple silicon Mac and Xcode; the local build only ships WebKit.

## What it is not
Not yet usable on Linux, and Windows remains in alpha. Extension compatibility varies. Many open tickets.

## Alternatives
No alternative repository named in the README.

## For you
Only interesting on Mac to separate client and personal accounts; for the rest of your job, nothing to integrate.
