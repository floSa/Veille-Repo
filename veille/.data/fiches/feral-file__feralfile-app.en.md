# feral-file/feralfile-app

> **Archived Flutter application** to collect and display digital art tied to Ethereum and Tezos.

## The problem
Purchased digital artworks are scattered and hard to display on a screen.

## What it actually does
Gathers Ethereum and Tezos collections, sorts images, videos and interactive works.
Casts to compatible screens, with the phone as remote control.
`main.dart` launches the screens, which use widgets, services and an ObjectBox database.

## How it is wired
```mermaid
flowchart TD
  M["lib/main.dart"] --> S["lib/screen"]
  S --> V["lib/view"]
  S --> U["lib/util"]
  U --> MD["lib/model"]
  MD --> DB["lib/objectbox-model.json"]
  M --> P["ios, android, macos, windows"]
```

## Trying it
```bash
git submodule update --init --recursive
cp .env.example .env
cp .env.secret.example .env.secret
flutter run --flavor inhouse
```

## Cost and gotchas
The development environment and credentials have to be requested from the Feral File team.
The repository is no longer maintained: development continues in feral-file/ff-app.

## What it is not
Not a standalone wallet or an active project.
The license is not identified by GitHub.

## Alternatives
- feral-file/ff-app: successor designated by the README.

## For you
Skip it: an archived consumer application, unrelated to data and AI.
