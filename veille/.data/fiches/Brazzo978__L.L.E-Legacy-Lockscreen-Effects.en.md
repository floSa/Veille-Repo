# Brazzo978/L.L.E-Legacy-Lockscreen-Effects

> **Recreates on recent Android the lock screen effects of old phones.**

## The problem
The effects of old Samsung, LG and Sony phones are gone.
Until now, getting them back meant keeping an old device.

## What it actually does
An accessibility service detects the lock and overlays the chosen effect.
A workshop for tuning the effects, without root.
No Internet permission; captures stay on the device.

## How it is wired
```mermaid
flowchart TD
  MAN["AndroidManifest.xml"] --> CTRL["ControlActivity.java"]
  CTRL --> WIZ["SetupWizardActivity.java"]
  MAN --> ACC["ChargingAccessibilityService.java"]
  ACC --> OV["OverlayService.java"]
  OV --> REN["UnlockEffectRenderer.java"]
  CFG["EffectWorkshopConfig.java"] --> REN
  REN --> NAT["ports natifs C"]
```

## Trying it
No command documented in the README: install the APK from the official release and check the SHA-256.

## Cost and gotchas
Android 6 and ARM64. Accessibility is broad access, and the advanced log may contain personal data.

## What it is not
It is not a full replacement lock screen.
Behaviour varies with manufacturers and updates.

## Alternatives
None cited in the README.

## For you
Skip: phone customisation, unrelated to your work.
