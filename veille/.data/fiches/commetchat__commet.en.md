# commetchat/commet

> Matrix **messaging client** for Windows, Linux and Android, with end-to-end encryption.

## The problem
Matrix clients often offer either few features or a cluttered interface.
Proprietary messengers raise privacy questions.

## What it actually does
It offers encryption, threads, spaces, multiple accounts, custom emojis and search in encrypted rooms.
The Flutter application relies on the Tiamat kit and on Rust code.
macOS and iOS are planned for later.

## How it is wired
```mermaid
flowchart TD
  M["commet/lib/main.dart"] --> L["commet/lib"]
  L --> T["tiamat/lib"]
  L --> RB["rust/rust_builder"]
  RB --> RR["rust/rust"]
  L --> MW["matrix_widget_api"]
  MW --> CAL["widgets/calendar"]
```

## Trying it
```bash
cd commet
flutter pub get
dart run scripts/codegen.dart
flutter run --dart-define BUILD_MODE=debug --dart-define PLATFORM=linux
```

## Cost and gotchas
Free, with an account on a Matrix server. Compiling requires Flutter 3.47.9, Rust and several system libraries.

## What it is not
Not a Matrix server. iOS and macOS are not yet supported.

## Alternatives
None cited in the README.

## For you
Skip unless your team uses Matrix, since the tool adds nothing to data or AI work.
