# duckduckgo/apple-browsers

> **Source code of the DuckDuckGo browsers for iOS and macOS and their libraries.**

## The problem
Two browsers on two platforms have to share their features without duplicating them.

## What it actually does
Each application depends on local packages then on `SharedPackages`: navigation, AI chat, VPN.
Maestro scenarios, pixel definitions and fastlane handle testing, measurement and delivery.

## How it is wired
```mermaid
flowchart TD
  IOS["iOS/DuckDuckGo"] --> IL["iOS/LocalPackages"]
  MAC["macOS/DuckDuckGo"] --> ML["macOS/LocalPackages"]
  IL --> BSK["BrowserServicesKit"]
  ML --> BSK
  BSK --> INF["Infrastructure"]
  IOS --> AI["AIChat"]
  MAC --> VPN["VPN"]
```

## Trying it
```bash
git submodule update --init --recursive
cp iOS/Configuration/DuckDuckGoDeveloper.xcconfig iOS/Configuration/ExternalDeveloper.xcconfig
```

## Cost and gotchas
macOS, Xcode, SwiftLint and an Apple developer ID to sign.

## What it is not
Not the DuckDuckGo search engine or the Android or Windows browsers.
Not intended as a general-purpose library.

## Alternatives
No alternative repository named in the README.

## For you
Skip it: Swift browser code, outside your domain; useful only as a monorepo example.
