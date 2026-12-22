# Kavantix/sliver_tools

> **Sliver widgets missing from Flutter, for developers of complex scrolling screens.**

## The problem
Grouping, stacking or pinning slivers is painful with the Flutter framework alone. You have to write render objects yourself.

## What it actually does
`MultiSliver` groups several slivers into a single widget, with sticky headers.
`SliverStack` and `SliverClip` stack and clip, `SliverPinnedHeader` pins a header.
Other widgets animate size, limit width or add margin on the cross axis.

## How it is wired
```mermaid
flowchart TD
  L["lib/sliver_tools.dart"] --> MS["multi_sliver.dart"]
  L --> SS["sliver_stack.dart"]
  L --> PH["sliver_pinned_header.dart"]
  MS --> RMS["rendering/multi_sliver.dart"]
  SS --> RSS["rendering/sliver_stack.dart"]
  PH --> RPH["rendering/sliver_pinned_header.dart"]
  T["test/multi_sliver_test.dart"] --> MS
```

## Trying it
No installation command documented in the README. Usage example:
```bash
# dans un CustomScrollView : MultiSliver(pushPinnedChildren: true, children: [...])
```

## Cost and gotchas
Free, but assumes a Flutter project. The last push dates from June 2024.

## What it is not
It is not a visual component library: only layout building blocks for scrolling. Compatibility with recent Flutter versions is not documented.

## Alternatives
No alternative named in the README.

## For you
Skip, since this is Flutter mobile layout with no connection to data or AI.
