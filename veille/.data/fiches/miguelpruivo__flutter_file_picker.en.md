# miguelpruivo/flutter_file_picker

> **Flutter plugin** for picking files and folders with each platform's native explorer.

## The problem
Opening a file picker differs between Android, iOS, desktop and web.

## What it actually does
Single or multiple selection, extension filter, folder choice and save dialog.
Federated architecture: a common interface and one package per platform.
Maintenance has changed hands from its creator, Miguel Ruivo.

## How it is wired
```mermaid
flowchart TD
  R["pubspec.yaml"] --> PI["platform_interface"]
  PI --> A["android"]
  PI --> D["darwin"]
  PI --> L["linux"]
  PI --> W["web"]
  EX["example/lib/main.dart"] --> PI
```

## Trying it
```bash
# pubspec.yaml : file_picker: ^13.0.0
```
Then `FilePicker.pickFile()` in Dart; no shell command documented.

## Cost and gotchas
Free; real need: Flutter. v13 changes `PlatformFile.length()` to a `Future`. macOS requires permissions.

## What it is not
Not a file manager nor an upload service.

## Alternatives
No alternative repository named in the README.

## For you
Ignore unless you are developing a Flutter application.
