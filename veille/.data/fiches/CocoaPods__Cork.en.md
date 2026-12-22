# CocoaPods/Cork

> **Ruby module for console output**, used by CocoaPods, for authors of command-line tools.

## The problem
Formatting sections, lists and warnings by hand repeats itself from one tool to the next.

## What it actually does
The Board class writes messages and notices in green.
It displays sections with labelled lists.
It records warnings with suggested actions, then prints them.

## How it is wired
```mermaid
flowchart TD
  GEM["cork.gemspec"] --> ENTRY["lib/cork.rb"]
  ENTRY --> BOARD["board.rb"]
  ENTRY --> VER["gem_version.rb"]
  BOARD --> WRAP["text_wrapper.rb"]
  SPEC["spec/board_spec.rb"] --> BOARD
```

## Trying it
No shell command documented; usage is in Ruby with Cork::Board.new().

## Cost and gotchas
Ruby required. Last push in November 2025.

## What it is not
It is not an argument parsing framework.
It is not an interactive terminal interface.

## Alternatives
No alternative named in the README.

## For you
Skip: a Ruby utility, with no equivalent use in a Python stack.
