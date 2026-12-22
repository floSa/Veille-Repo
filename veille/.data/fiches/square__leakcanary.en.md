# square/leakcanary

> Android memory leak detection **library**, for application developers.

## The problem
Android memory leaks cause slowdowns and crashes that are hard to locate.

## What it actually does
Based on the tree: `object-watcher` tracks destroyed objects.
The `shark` family analyses the heap dump; the Android module displays the result.
`plumber` fixes known system leaks.

## How it is wired
```mermaid
flowchart TD
  O["object-watcher"] --> C["android-core"]
  C --> A["shark-android"]
  H["shark-hprof"] --> G["shark-graph"]
  G --> S["shark"]
  S --> A
```

## Trying it
No command documented in the README: it points to square.github.io/leakcanary.

## Cost and gotchas
Free, Apache-2.0. A tool designed for Android development builds.

## What it is not
Not a general-purpose profiler or a tool for Python or servers.
The README details nothing.

## Alternatives
None named in the README.

## For you
Outside the data and MLOps scope, except for an Android application with on-device inference.
