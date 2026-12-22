# tiktok/tiktok-opensdk-ios

> **Official iOS SDK** for signing in with TikTok and sharing images and videos to it.

## The problem
Integrating TikTok login and sharing by hand means handling URLs, responses and universal links.
The SDK wraps it.

## What it actually does
Provides three Swift libraries: Core, Auth and Share.
Core handles URLs and the exchange with the TikTok application.
Auth returns an authorization code; Share sends local media.
Installs through Swift Package Manager or Cocoapods.

## How it is wired
```mermaid
flowchart TD
  auth["TikTokOpenAuthSDK"] --> core["TikTokOpenSDKCore"]
  share["TikTokOpenShareSDK"] --> core
  login["LoginDemo"] --> auth
  sdemo["ShareDemo"] --> share
  pkg["Package.swift"] --> core
```

## Trying it
```bash
pod install --repo-update
```

## Cost and gotchas
Developer account, application review, then Client Key and Secret. iOS 12 minimum.
The demos require a universal link and a provisioning profile. Last push in 2024.

## What it is not
Not a data API nor a server-side publishing API.
Not usable without approval from the TikTok portal.

## Alternatives
None cited in the README.

## For you
Skip: a mobile social sharing SDK, of no use in data or MLOps.
