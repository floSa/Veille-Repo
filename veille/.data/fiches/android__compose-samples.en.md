# android/compose-samples

> **Collection of Android Studio projects** illustrating Jetpack Compose, for Android developers.

## The problem
A UI API's documentation does not show how to structure a whole application.

## What it actually does
It provides separate apps: blog (Jetnews), chat (Jetchat), ordering (Jetsnack), podcast (Jetcaster), email (Reply), sleep tracking.
They cover themes, animations, custom layouts, large screens, TV and watch.
Some old demos have been removed.

## How it is wired
View limited to the Jetnews sample.
```mermaid
flowchart TD
  M["MainActivity"] --> N["JetnewsNavGraph"]
  N --> H["HomeRoute"]
  H --> V["HomeViewModel"]
  V --> A["AppContainerImpl"]
  A --> R["PostsRepository"]
  R --> F["FakePostsRepository"]
  G["widget Glance"] --> A
```

## Trying it
```bash
./scripts/format.sh
./gradlew spotlessCheck
```
To run the apps, import the project into Android Studio.

## Cost and gotchas
Android Studio required. Each sample is built separately.
The demo data is fake.

## What it is not
Not a library to import nor a ready-to-publish app template.
Removed samples are only found in the history.

## Alternatives
- Now in Android: a complete app following the architecture recommendations.

## For you
Skip: learning Android UI, of no interest for a data or MLOps profile.
