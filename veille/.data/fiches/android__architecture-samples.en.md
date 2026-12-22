# android/architecture-samples

> **An Android to-do app illustrating testable architectures, for mobile developers.**

## The problem
Structuring an Android application so that it stays testable is far from obvious.

## What it actually does
It shows a single-activity Jetpack Compose interface, one ViewModel per screen, flows and coroutines.
The data layer combines a repository, Room and a fake remote source.
Hilt injects the dependencies; unit, integration and end-to-end tests are provided.

## How it is wired
```mermaid
flowchart TD
  A["TodoActivity.kt"] --> N["TodoNavGraph.kt"]
  N --> S["TasksScreen.kt"]
  S --> VM["TasksViewModel.kt"]
  VM --> REP["DefaultTaskRepository.kt"]
  REP --> DB["ToDoDatabase.kt"]
  REP --> NET["TaskNetworkDataSource.kt"]
```

## Trying it
```bash
git clone git@github.com:android/architecture-samples.git
```

## Cost and gotchas
Free. You need Android Studio, and must pick the branch you want before opening the project.

## What it is not
Neither a template, nor a design showcase, nor a production app with networking and authentication.

## Alternatives
- Now in Android: a sample app closer to production, cited by the README.

## For you
Skip: learning Android development, outside the data and MLOps scope.
