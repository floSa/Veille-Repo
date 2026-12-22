# sameerasw/essentials

> Android toolbox of convenience settings and workarounds, mainly for Pixel phones.

## The problem
Android and Pixels leave gaps in ergonomics and customization. Otherwise you have to stack several small apps.

## What it actually does
The app offers quick settings tiles, widgets, button remapping and trigger-based automations. It adds an "Island" overlay, a keyboard with suggestions and image watermarking. Advanced controls go through Shizuku or root. A Wear OS version is mentioned.

## How it is wired
```mermaid
flowchart TD
  U["Feature screens"] --> S["SettingsRepository.kt"]
  A["Accessibility service"] --> H["System handlers"]
  H -.-> SH["Shizuku ou root"]
  E["AutomationEditorActivity.kt"] --> D["DIY automation model"]
  AS["AutomationService.kt"] --> AM["AutomationManager.kt"]
  AM --> X["Action executors"]
```

## Trying it
No installation command: you install an APK. Only translation validation is documented.
```bash
python3 scripts/validate_strings.py
python3 scripts/validate_strings.py --fix
```

## Cost and gotchas
Installed outside the Play Store: you must disable Play Protect, or even advanced protection. The accessibility and notification permissions are sensitive.

## What it is not
It is not a standalone root module. The README gives little detail on each feature, and the architecture was only partially sampled.

## Alternatives
- rushiranpise/Shizuku-Next: a command provider to pair with it, not a replacement.

## For you
Skip: phone customization, and installing it requires lowering Android protections for a benefit unrelated to your job.
