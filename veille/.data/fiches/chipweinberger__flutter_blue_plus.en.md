# chipweinberger/flutter_blue_plus

> Flutter Bluetooth Low Energy **plugin**, for mobile application developers.

## The problem
Talking to a Bluetooth LE device from Flutter requires different native code per platform.

## What it actually does
The README is reduced to a pointer to the main package.
From the code, a single Flutter API goes through a common interface to Android, Darwin and Linux implementations.
Migration and mocking files are present.

## How it is wired
```mermaid
flowchart TD
  FBP["packages/flutter_blue_plus"] --> PI["platform_interface"]
  PI --> AND["flutter_blue_plus_android"]
  PI --> DAR["flutter_blue_plus_darwin"]
  PI --> LIN["flutter_blue_plus_linux"]
  MIG["MIGRATION.md"] --> FBP
```

## Trying it
No command documented in the provided README.

## Cost and gotchas
The license is not recognized by GitHub: read the file before any commercial use.

## What it is not
Not a classic Bluetooth layer: only Low Energy is announced.
Windows and Web do not appear in the listed implementations.

## Alternatives
Not documented.

## For you
Skip unless you have a mobile project with sensors: the license to check comes on top of a README that does not allow the tool to be assessed.
