# nisrulz/flutter-examples

> **A collection of small Flutter applications**, one per feature, for learning by example.

## The problem
A framework's documentation does not always show an isolated feature in a running application.

## What it actually does
Dozens of standalone applications, one per folder.
In each, `lib/main.dart` sets up the application and `lib/example.dart` holds the demonstrated code.
A root `Makefile` prepares the dependencies of all the examples.

## How it is wired
```mermaid
flowchart TD
  mk["Makefile"] --> ex["dossiers d'exemples"]
  ex --> main["lib/main.dart"]
  main --> code["lib/example.dart"]
  code --> android["android"]
  code --> ios["ios"]
  mk --> ad["using_platform_adaptive"]
```

## Trying it
```bash
git clone https://github.com/nisrulz/flutter-examples.git
cd flutter-examples
make packages
cd <example-folder>
flutter run
```

## Cost and gotchas
Free; requires the Flutter SDK and an emulator or device for the mobile examples.

## What it is not
It is not a library or a complete application template.

## Alternatives
The README mentions the Official Flutter Samples and Awesome Flutter as places where the repository is cited.

## For you
Skip it unless you have to prototype a mobile application around a model: it is Flutter learning material.
