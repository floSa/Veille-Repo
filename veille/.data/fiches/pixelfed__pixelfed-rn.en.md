# pixelfed/pixelfed-rn

> **Official mobile application** of Pixelfed, in React Native, for users of the decentralized network.

## The problem
A federated photo-sharing network needs its own mobile client for publishing and browsing.
Without it, you have to go through the browser.

## What it actually does
File-based routing in `src/app`, with public screens (login) and authenticated screens.
Components call mutation hooks that go through `src/lib/api.ts` to the Pixelfed instance.
`AuthProvider` supplies the token; a cache manages client-side state.

## How it is wired
```mermaid
flowchart TD
  A["src/app/_layout.tsx"] --> H["src/state/AuthProvider.tsx"]
  A --> C["src/app/(auth)/(tabs)/index.tsx"]
  C --> E["src/components/post/FeedPost.tsx"]
  E --> J["src/hooks/mutations/useLikeMutation.ts"]
  J --> I["src/lib/api.ts"]
  H --> I
  I --> K["src/state/cache.ts"]
```

## Trying it
No command documented in the README; it points to downloading the app.

## Cost and gotchas
An account on a Pixelfed instance is required.
The README documents neither the build nor the configuration; the AGPL-3.0 license requires sharing modifications.

## What it is not
Not the Pixelfed server, only the mobile client.
Nor is it a model of documentation: the README is limited to the download and contacts.

## Alternatives
None named in the README.

## For you
Skip: a social network client brings nothing to data or AI work, except for studying a real Expo application.
