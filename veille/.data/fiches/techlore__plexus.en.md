# techlore/plexus

> **Collaborative database** of Android app compatibility on phones without Google services.

## The problem
On a ROM without Google Play Services or with microG, you don't know whether an app will work.
Feedback is scattered.

## What it actually does
The service indicates which apps work, fail or are limited, based on community ratings.
The data can be browsed on the site, in the Android app or through a documented API.
The repository contains the API and the site, written with Phoenix.

## How it is wired
```mermaid
flowchart TD
  R["router.ex"] --> AC["app_controller.ex"]
  R --> RC["rating_controller.ex"]
  R --> H["live/home_live.ex"]
  AC --> A["plexus/apps.ex"]
  RC --> RT["plexus/ratings.ex"]
  A --> REPO["plexus/repo.ex"]
  RT --> REPO
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free to browse; GPL-3.0 license for the code.
Quality depends on contributions.

## What it is not
It is not the Android app: this issue tracker covers the API and the site.
Ratings do not guarantee that things will work on your device.

## Alternatives
No alternative named in the README.

## For you
Skip it: useful for a de-Googled phone, with no role in data work.
