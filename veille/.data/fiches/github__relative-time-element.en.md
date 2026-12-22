# github/relative-time-element

> Web element that displays a localized or relative date, updated in the browser.

## The problem
Cached HTML cannot adapt dates to the visitor's time zone and language.

## What it actually does
The `relative-time` tag reads the `datetime` attribute and replaces the text using the `Intl` APIs.
Relative, date or duration formats, with adjustable threshold, precision and time zone.
Without JavaScript, the default text remains displayed.

## How it is wired
```mermaid
flowchart TD
  IDX["index.ts"] --> DEF["define.ts"]
  DEF --> RTE["relative-time-element.ts"]
  RTE --> DUR["duration.ts"]
  RTE --> ICA["intl-cache.ts"]
  DUR --> PON["duration-format-ponyfill.ts"]
```

## Trying it
```bash
npm install @github/relative-time-element
```

## Cost and gotchas
Free, MIT. Older browsers need an `Intl` polyfill.

## What it is not
Not a date manipulation library.
Several formats are deprecated.

## Alternatives
- local_time: the Basecamp component it takes inspiration from.
- jquery-timeago: older jQuery option.

## For you
Skip: useful only if you write a web interface with timestamps.
