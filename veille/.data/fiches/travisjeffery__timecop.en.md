# travisjeffery/timecop

> Ruby library that freezes or shifts time in tests.

## The problem
Code that depends on the date is hard to test reproducibly.

## What it actually does
Mocks `Time.now`, `Date.today`, `DateTime.now` and, optionally, `Process.clock_gettime`.
Lets you freeze, travel or speed up time, with nested blocks.
A safe mode enforces the block syntax to restore the time.

## How it is wired
```mermaid
flowchart TD
  TC["lib/timecop.rb"] --> CORE["timecop/timecop.rb"]
  TC --> EXT["time_extensions.rb"]
  CORE --> STK["time_stack_item.rb"]
  TT["timecop_test.rb"] --> CORE
  TAS["active_support_test.rb"] --> EXT
```

## Trying it
```bash
bundle add timecop
```

## Cost and gotchas
Free, no dependencies; the actual requirement is a Ruby project.
Do not mix Ruby's `Date.today` with Rails date methods.

## What it is not
Does not change the system clock or database clocks.
Without a call to `Timecop.return`, the mocked time stays active.

## Alternatives
No alternative named in the README.

## For you
Skip it: reserved for Ruby, whereas the data and AI stack is mostly Python.
