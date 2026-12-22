# cashapp/paparazzi

> **Android library** for screenshot testing, without a device or emulator.

## The problem
Checking how Android screens look requires a device or an emulator, slow and unstable in CI.
Visual regressions go unnoticed.

## What it actually does
It renders views or composables in a JUnit 4 or 5 test.
A Gradle plugin records reference images then compares them, with an HTML report and the differences.
Git LFS is recommended to store the images.

## How it is wired
```mermaid
flowchart TD
  G["paparazzi-gradle-plugin"] --> P["paparazzi/src"]
  J["paparazzi-junit-jupiter"] --> P
  V["paparazzi-junit-vintage"] --> P
  S["sample/src"] --> G
  PR["paparazzi-preview-processor"] --> A["paparazzi-annotations"]
```

## Trying it
```bash
./gradlew :sample:testDebug
./gradlew :sample:recordPaparazziDebug
./gradlew :sample:verifyPaparazziDebug
```

## Cost and gotchas
You need an Android project with Gradle.
Lottie and `LocalInspectionMode` require workarounds; the cited version is a 2.0.0 alpha.

## What it is not
It is not an interaction test on a real device.
Off-device rendering can differ from hardware behavior.

## Alternatives
None named in the README.

## For you
Skip: an Android development tool, with no use in data science or MLOps.
