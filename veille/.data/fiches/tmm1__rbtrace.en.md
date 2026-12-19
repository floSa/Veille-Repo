# tmm1/rbtrace

> Live-traces the method calls of a running Ruby process, like strace for Ruby.

## The problem
Understanding what an already-running Ruby process is doing (slowness, GC, memory) without restarting or modifying it.

## What it actually does
You run `require 'rbtrace'` in the target process, then attach to it by PID. Modes: firehose, slow calls, chosen methods (with argument values), GC, memory report, backtraces of all threads. Predefined tracers for ActiveRecord and I/O. Linux and macOS.

## How it is wired
Simplified diagram based on the card, no diagram provided.
```mermaid
flowchart LR
  A[server.rb avec require rbtrace] --> B[Processus Ruby]
  C[rbtrace -p PID] --> B
  B --> D[Appels de méthodes]
  D --> C
```

## Trying it
```bash
gem install rbtrace
rbtrace --help
rbtrace -p 87854 -m sleep
rbtrace -p 87854 --slow=250
```

## Cost and gotchas
Requires Ruby (1.8 to 2.2 and beyond, according to the README) and a process that loads the gem. `--firehose` is not reliable on macOS. The README says the overhead is minimal, without measuring it.

## What it is not
Not a flamegraph profiler, and useless outside Ruby. The README still lists unfinished work (a dedicated channel for irb, conditional triggers).

## Alternatives
No alternative named in the README.

## For you
Ignore: a Ruby diagnostic tool, with no use in a Python data, AI or MLOps stack.
