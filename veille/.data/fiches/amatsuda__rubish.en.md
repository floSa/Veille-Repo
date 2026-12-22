# amatsuda/rubish

> **Unix shell written in Ruby, bash compatible, for developers who mix shell and Ruby.**

## The problem
Bash is painful as soon as the logic goes beyond chaining commands.
Switching to a Ruby script loses the comfort of the interactive terminal.

## What it actually does
Shell syntax is parsed then compiled into Ruby code executed by the VM.
You mix commands and Ruby: `{ }` conditions, iterator blocks, `ls().sort.uniq` chaining.
It completes commands from their `--help` and can serve as a login shell.
A restricted `-r` mode disables Ruby integration.

## How it is wired
```mermaid
flowchart TD
  BN["bin/rubish"] --> EX["exe/rubish"]
  EX --> MAIN["lib/rubish.rb"]
  MAIN --> ARI["lib/rubish/arithmetic.rb"]
  MAIN --> AW["array_word.rb"]
  ARI --> EVAL["arithmetic_evaluator.rb"]
  TS["test/"] --> MAIN
```

## Trying it
```bash
brew tap amatsuda/rubish
brew install --HEAD rubish
rubish -c 'echo hello'
```

## Cost and gotchas
Free, but an installed Ruby is required; Homebrew is only documented for macOS and only installs the HEAD version.
Bash compatibility is announced by the author, who asks you to report failing scripts.

## What it is not
Not just a Ruby scripting library: it is a full shell.
Total compatibility with bash is a stated goal, not a result demonstrated by the README.

## Alternatives
No alternative repository named in the README.

## For you
Watch only: useful if you write Ruby, otherwise your data and Python stack gains nothing.
