# carp-dk/carp-health-flutter

> **Flutter plugin** reading and writing Apple Health and Health Connect data.

## The problem
The two health platforms have different native APIs.

## What it actually does
Handles permissions, reading, writing, workouts, GPS routes, meals and deletion.
The API of `lib/health.dart` calls native code through a platform channel.

## How it is wired
```mermaid
flowchart TD
  EX["example/lib"] --> HD["lib/health.dart"]
  HD --> S["lib/src"]
  S --> A["android/src Health Connect"]
  S --> I["ios/health HealthKit"]
  T["test/unit"] --> S
```

## Trying it
No install command documented. Typical call:
```dart
final health = Health();
await health.configure();
bool requested = await health.requestAuthorization(types);
```

## Cost and gotchas
iOS 15 minimum, Health Connect app on Android, reading limited to 30 days without the history permission.
Health data: privacy policy required by Google.

## What it is not
Google Fit is no longer supported.
Filtering manual entries on Android is not reliable.

## Alternatives
Not documented.

## For you
Skip unless you collect health data through a mobile app: it is not an analysis tool.
