# facebook/facebook-android-sdk

> **Official SDK** for integrating Facebook login, sharing and measurement into an Android app.

## The problem
Wiring up Facebook login or ad analytics by hand means handling authentication and API calls yourself.

## What it actually does
Publishes separate Maven modules: core, login, share, messenger, applinks and marketing, or a complete package. Covers login, sharing, App Links, analytics, Graph API. Authentication in an embedded WebView of the app is no longer supported.

## How it is wired
```mermaid
flowchart TD
  AGG["facebook - SDK complet"] --> LOGIN["facebook-login"]
  AGG --> SHARE["facebook-share"]
  LOGIN --> COMMON["facebook-common"]
  SHARE --> COMMON
  MSG["facebook-messenger"] --> COMMON
  COMMON --> CORE["facebook-core"]
  SAMP["samples/FBLoginSample"] --> AGG
```

## Trying it
No shell command. In `app/build.gradle`:
```gradle
implementation 'com.facebook.android:facebook-login:latest.release'
```

## Cost and gotchas
Free, with a Meta developer account and platform terms. The real requirement is Android and Gradle. Initialise only in the main process. `latest.release` makes builds non-reproducible.

## What it is not
It is not open source code in the usual sense: Facebook Platform licence. Integrating it shares usage data with Facebook, and the app publisher must obtain users' consent.

## Alternatives
None named in the README.

## For you
Nothing for a data or MLOps profile: this is mobile development tied to an advertising platform.
