# claration/Feather

> **iOS sideloading application** that signs and installs apps with a developer certificate.

## The problem
Installing an application outside the App Store requires signing it yourself, which usually goes through a computer.

## What it actually does
Signs and installs applications from the device, with developer certificates.
Reads AltStore repositories and displays details of applications and certificates.
Lets you change an app's appearance and inject `.deb` or `.dylib` files via Ellekit.
Announces no tracking or analytics.

## How it is wired
```mermaid
flowchart TD
  APP["FeatherApp.swift"] --> VIEWS["Feather/Views"]
  VIEWS --> BACK["Feather/Backend"]
  BACK --> ZSIGN["Zsign signature"]
  BACK --> KIT["IDeviceKitten installation"]
  BACK --> ALT["AltSourceKit depots AltStore"]
  VIEWS --> NIMBLE["NimbleKit"]
```

## Trying it
No command documented: download the latest `.ipa` from the published releases.

## Cost and gotchas
You need a developer certificate, hence an account with Apple depending on the case. The README does not say how to obtain this certificate nor how to install the application the first time.

## What it is not
It is not an app store nor a jailbreak. Injecting modifications into third-party apps is your responsibility, licenses included.

## Alternatives
No alternative named in the README.

## For you
Skip: a personal iOS utility unrelated to data, AI or MLOps.
