# ReChronoRain/HyperCeiler

> **LSPosed module** that modifies the behavior of HyperOS on rooted Xiaomi phones.

## The problem
HyperOS offers no settings to change the behavior of its system applications.

## What it actually does
Injects hooks into a long list of system applications (interface, home screen, settings, security, camera and others). The application lets you enable features one by one and then restart the affected scope. Targets HyperOS 3.0 on Android 16.

## How it is wired
```mermaid
flowchart TD
  app["app/src"] --> core["library/core"]
  core --> hook["library/libhook"]
  core --> common["library/common"]
  hook --> hidden["library/hidden-api"]
  app --> prov["library/provision"]
  tests["tests"] --> hook
```

## Trying it
No command documented: enable the module in LSPosed, then the features in the application, and restart the scope.

## Cost and gotchas
Free, but it needs root and LSPosed, hence a risk for the phone and its warranty. Coverage is incomplete according to the authors; third-party or heavily modified ROMs are not supported.

## What it is not
Not compatible with Android 11 to 13, nor maintained long-term for HyperOS 2. Features dwindle as the system gets updated.

## Alternatives
None named as a substitute in the README.

## For you
Skip: customization of a specific phone, unrelated to your work.
