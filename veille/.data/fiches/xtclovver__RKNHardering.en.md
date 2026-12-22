# xtclovver/RKNHardering

> A **self-diagnosis Android app**: is your VPN or proxy detectable by Russian censorship?

## The problem
A VPN user does not know which signals from their phone give them away, in a country that filters these tools.

## What it actually does
Runs checks in parallel: GeoIP, IP comparison, network capabilities, interfaces, routes, DNS, open proxies and local APIs, native and location signals. `VerdictEngine` derives a verdict from them. Implements the methodology attributed to the Russian regulator.

## How it is wired
```mermaid
flowchart TD
  R["VpnCheckRunner"] --> G["GeoIpChecker"]
  R --> D["DirectSignsChecker"]
  R --> B["BypassChecker"]
  R --> N["NativeSignsChecker"]
  G --> V["VerdictEngine"]
  D --> V
  B --> V
  N --> V
```

## Trying it
No command documented: download from GitHub or F-Droid.

## Cost and gotchas
Android 8.0 minimum. Third-party services receive your IP address. Some options request precise location. One option tests weak credentials on local proxies. Documentation in Russian.

## What it is not
Not a VPN or a circumvention tool. A negative verdict does not guarantee invisibility, and several checks are in beta or limited without root.

## Alternatives
No alternative named in the README.

## For you
Skip: a mobile privacy topic, contributing nothing to data or MLOps work.
