# eu-digital-identity-wallet/av-app-android-wallet-ui

> **Reference Android application to prove you are of age, intended for Member States.**

## The problem
Proving your age online without a common solution forces every country to rebuild everything.

## What it actually does
Obtains, stores and presents an age attestation to online services, via OpenID4VCI and OpenID4VP. Derived from the EUDI wallet, split into Gradle modules. A demo issuer and verifier are online.

## How it is wired
```mermaid
flowchart TD
  APP["app"] --> ASM["assembly-logic"]
  ASM --> ONB["onboarding-feature"]
  ISS["issuance-feature"] --> BIZ["business-logic"]
  PRES["presentation-feature"] --> BIZ
  BIZ --> STO["storage-logic"]
  BIZ --> NET["network-logic"]
```

## Trying it
No command documented in the README, which refers to the build guide.

## Cost and gotchas
Android API 29 minimum. Production requires hardening, secure storage, key management and legal compliance, all on the integrator.

## What it is not
It is not an application ready to publish or a deployed official service. The demo is being updated.

## Alternatives
None named in the README.

## For you
Skip it, since this is mobile digital identity, unrelated to data or MLOps.
