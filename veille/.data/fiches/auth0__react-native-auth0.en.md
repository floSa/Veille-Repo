# auth0/react-native-auth0

> Auth0 authentication SDK for React Native and Expo applications.

## The problem
Coding mobile authentication (redirects, tokens, secure storage) is delicate.

## What it actually does
Login and logout through Universal Login, with the `useAuth0` hook or the `Auth0` class.
Stores credentials encrypted (Keychain, Shared Preferences) and renews them.
Adds biometrics if needed, with a native or web adapter.

## How it is wired
```mermaid
flowchart TD
  HK["Auth0Provider.tsx"] --> FA["Auth0ClientFactory.ts"]
  FA --> NA["NativeAuth0Client.ts"]
  FA --> WA["WebAuth0Client.ts"]
  NA --> NB["NativeBridgeManager.ts"]
  NB --> AND["A0Auth0Module.kt"]
  NB --> IOS["NativeBridge.swift"]
```

## Trying it
```bash
npm install react-native-auth0 --save
cd ios && pod install
```

## Cost and gotchas
Auth0 account required; v5 requires React 19, React Native 0.78 or Expo 53, and does not work with Expo Go. Universal Links require a paid Apple account.

## What it is not
It is not an identity server: everything goes through the Auth0 service.

## Alternatives
No alternative named in the README.

## For you
Skip: a mobile SDK, relevant only if a React Native app exposes your models behind Auth0.
