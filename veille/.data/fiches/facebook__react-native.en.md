# facebook/react-native

> **Old address** of the React Native framework, same README as react/react-native.

## The problem
Developing two distinct native applications for iOS and Android doubles the work.

## What it actually does
The content is that of React Native: React components rendered as native views, native modules and Fast Refresh.
Its last push (2026-10-26) is older than that of react/react-native (2026-11-23).

## How it is wired
```mermaid
flowchart TD
  components["React Components"] --> bridge["Native Module Bridge"]
  bridge --> registry["Native Module Registry"]
  bridge --> hermes["Hermes JS Engine"]
  ui["UIManager.h"] --> renderer["Renderer"]
  bridge --> ui
  metro["Metro Bundler"] --> components
```

## Trying it
```bash
npx create-expo-app@latest
```

## Cost and gotchas
Free under MIT. The diagram provided describes a "bridge" taken from a generic analysis, to be treated with caution.

## What it is not
It is not a second, distinct project. To follow developments, target the react/react-native repository.

## Alternatives
- react/react-native: same project, more recent activity.

## For you
Duplicate of another entry in the watch: follow only react/react-native to avoid reading the same thing twice.
