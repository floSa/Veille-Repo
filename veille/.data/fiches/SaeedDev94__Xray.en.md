# SaeedDev94/Xray

> **Graphical Android client for the Xray-core proxy engine.**

## The problem
Xray-core is used through configuration files, which are impractical on a phone.

## What it actually does
Stores profiles and links in a Room database and generates the configuration.
An Android VPN service hands it to the Go library XrayCore and to native JNI code.
APKs are published per architecture.

## How it is wired
```mermaid
flowchart TD
  ACT["MainActivity"] --> REPO["ProfileRepository"]
  REPO --> DB["XrayDatabase"]
  ACT --> HLP["ConfigHelper"]
  HLP --> SVC["TProxyService.kt"]
  SVC --> LIB["lib/core.go"]
  SVC --> JNI["app/src/main/jni"]
```

## Trying it
No command documented in the README; download the APK matching your architecture.

## Cost and gotchas
Free, but you need an Xray server of your own or provided by a third party.

## What it is not
Not a VPN service: no server is provided.
The README documents almost nothing.

## Alternatives
None named in the README.

## For you
Skip: a mobile network client, outside your field.
