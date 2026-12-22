# CircuitVerse/mobile-app

> CircuitVerse's **Flutter mobile app** for managing logic circuits, groups and assignments.

## The problem
Teachers and students want to access the CircuitVerse platform from a phone.

## What it actually does
Groups and assignments with grading, forking and management of circuit projects, profile.
MVVM architecture: views, viewmodels, API services and local storage, injection through `locator`.
An interactive book feature is self-contained.

## How it is wired
```mermaid
flowchart TD
M["lib/main.dart"] --> D["lib/locator.dart"]
M --> R["utils/router.dart"]
R --> V["ui/views"]
V --> VM["viewmodels"]
VM --> API["services/API"]
VM --> LS["local_storage_service.dart"]
API --> MO["lib/models"]
```

## Trying it
```bash
git clone https://github.com/CircuitVerse/mobile-app.git
flutter pub get
flutter pub run build_runner build --delete-conflicting-outputs
flutter run
```

## Cost and gotchas
Flutter 3.32.2 and Dart 3.8.1; OAuth credentials to be requested on Slack, not required to get started.
On local web, working around CORS requires `--disable-web-security`, never to be used outside development.

## What it is not
Neither the web simulator nor the backend, only a client of the API.

## Alternatives
None named in the README.

## For you
Skip, because it is an educational client for logic circuits unrelated to your work.
