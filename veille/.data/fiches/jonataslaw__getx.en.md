# jonataslaw/getx

> **Flutter toolbox**: state, navigation and dependency injection with little code.

## The problem
Managing state and routes in Flutter requires a lot of repetitive code and depends on the widget context.

## What it actually does
Makes a variable observable with `.obs` and refreshes the interface with `Obx`.
Navigates and shows dialogs without context.
Provides a dependency container, translation, themes and an HTTP and WebSocket client.
Each module is compiled only if used.

## How it is wired
```mermaid
flowchart TD
  ui["GetMaterialApp"] --> core["get_core"]
  core --> sm["get_state_manager"]
  core --> di["get_instance"]
  core --> nav["get_navigation"]
  core --> http["get_connect"]
  sm --> rx["get_rx"]
```

## Trying it
No command: add `get` to `pubspec.yaml` then import `package:get/get.dart`.

## Cost and gotchas
Free, MIT. More than 1,100 open issues.
Adopting routes, state and injection together ties the application tightly to the library.

## What it is not
Not Flutter's official mechanism.
The README's performance claims cannot be verified here.

## Alternatives
The README mentions BLoC and Provider without a repository link.

## For you
Skip: Flutter mobile development, unrelated to data or AI work.
