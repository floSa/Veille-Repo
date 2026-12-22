# aws-amplify/amplify-flutter

> **Flutter libraries** for connecting an application to AWS Amplify cloud services.

## The problem
Wiring AWS authentication, storage and APIs into a Flutter application requires a lot of repetitive code.

## What it actually does
Provides packages for authentication, storage, data, APIs and analytics.
Ready-to-use Authenticator component and per-developer cloud sandbox.
Six Flutter platforms targeted.

## How it is wired
```mermaid
flowchart TD
  AUTH["packages/auth"] --> CORE["amplify_core"]
  STO["packages/storage"] --> CORE
  AUTH --> SMI["packages/smithy"]
  STO --> SMI
  INFRA["infra/ CDK"] --> CAN["canaries/"]
  CAN --> AUTH
```

## Trying it
```bash
npm create amplify@latest -y
flutter pub get
npx ampx sandbox --outputs-format dart --outputs-out-dir lib
flutter run
```

## Cost and gotchas
AWS account required, pay-per-use billing of the services.
v1 has been obsolete since April 2025: use Gen 2.

## What it is not
It is not a backend: it relies on AWS by default.

## Alternatives
None cited in the README.

## For you
Skip, since Flutter mobile development on AWS does not overlap with data or AI work.
