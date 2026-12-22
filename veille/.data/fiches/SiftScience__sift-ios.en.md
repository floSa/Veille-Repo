# SiftScience/sift-ios

> **Sift fraud detection iOS SDK**, for developers of applications that are customers of the service.

## The problem
Detecting fraud on mobile requires signals about the device and its user.

## What it actually does
Collects device signals in the background, including jailbreak indicators.
Compresses them before sending to Sift.
Ties the activity to a user identifier; location can be turned off.

## How it is wired
```mermaid
flowchart TD
  HELLO["HelloSift"] --> PUB["Sift/Public/Sift.h"]
  PUB --> SIF["Sift/ Objective-C"]
  SIF --> GZ["NSData+GZIP.m"]
  PKG["Package.swift"] --> SIF
  POD["Sift.podspec"] --> SIF
  UT["SiftTests"] --> SIF
```

## Trying it
```bash
pod install
carthage update
```

## Cost and gotchas
A Sift account with credentials is mandatory. Location is sent unless disabled: must be disclosed to users.

## What it is not
It is not a local anti-fraud engine.
It cannot be used without the Sift service.

## Alternatives
No alternative named in the README.

## For you
Skip unless you are a Sift customer: the models stay on the vendor's side.
