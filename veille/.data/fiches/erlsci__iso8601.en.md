# erlsci/iso8601

> **Erlang library** that parses and formats dates, durations and intervals to the ISO 8601 standard.

## The problem
Erlang handles date tuples, not ISO 8601 strings.
Durations, intervals and ISO weeks are easy to miscalculate.

## What it actually does
Parses and formats dates, durations and the four forms of intervals.
Adds days, months and years, clamping to the last valid day of the month.
Accepts extended years, including negative ones via dedicated functions, and validates the calendar.

## How it is wired
```mermaid
flowchart TD
  RC["rebar.config"] --> IE["src/iso8601.erl"]
  MK["Makefile"] --> RC
  MK --> CV["scripts/check_coverage.escript"]
  T1["test/iso8601_tests.erl"] --> IE
  T2["test/iso8601_doc_tests.erl"] --> IE
  T3["test/prop_iso8601.erl"] --> IE
```

## Trying it
Dependency to add in `rebar.config`:
```bash
{iso8601, "~> 1.4"}
```

## Cost and gotchas
Free, MIT, you need an Erlang project. Repeating intervals are not handled.
Extended years are only accepted in the hyphenated format.

## What it is not
It is not time zone handling: `format` labels the tuple as UTC without converting.
`parse` rounds or truncates fractions of a second; you need `parse_exact` to keep them.

## Alternatives
No alternative named in the README.

## For you
Skip it unless you have an Erlang project: the library is well crafted but outside a Python data stack.
