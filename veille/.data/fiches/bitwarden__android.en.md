# bitwarden/android

> **Source code** of the Android application of the Bitwarden password manager.

## The problem
Remembering unique passwords on mobile is impractical without a vault or autofill.

## What it actually does
Authentication, Android autofill, including via accessibility, and browser integration.
Handles premium billing.
The README mostly documents the development setup and dependencies.

## How it is wired
```mermaid
flowchart TD
  U(("Utilisateur")) --> MA["MainActivity.kt"]
  AS["BitwardenAutofillService"] --> AP["AutofillProcessor"]
  AP --> PA["AutofillParser"]
  AP --> FB["FillResponseBuilder"]
  AC["AccessibilityService"] --> ACP["AccessibilityProcessor"]
  RQ["AuthRequestManager"] --> API["NewAuthRequestService"]
```

## Trying it
```bash
git clone https://github.com/bitwarden/android
```

## Cost and gotchas
Building requires Android Studio, JDK 21 and a GitHub read:packages token. Android 10 minimum.
Non-F-Droid variants embed Firebase, including Crashlytics.

## What it is not
Not the Bitwarden server, nor the desktop or iOS clients.

## Alternatives
None named in the README.

## For you
Skip as a repository: you can use the application, but the Android code brings nothing to a data profile.
