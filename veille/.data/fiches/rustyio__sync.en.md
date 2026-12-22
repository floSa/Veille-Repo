# rustyio/sync

> **Automatic recompilation** and hot reloading of Erlang code during development.

## The problem
In Erlang, every change means rerunning `make` and then reloading the module by hand. That friction breaks the flow.

## What it actually does
A scanner watches the timestamps of source and beam files, recompiles with the original options, reloads, and reports successes, warnings or errors in the console and on the desktop. A "patch" mode pushes a module to a cluster, and post-reload hooks can run tests.

## How it is wired
```mermaid
flowchart TD
  CFG["sync.sample.config"] --> OP["sync_options.erl"]
  SY["sync.erl"] --> SC["sync_scanner.erl"]
  OP --> SC
  SC --> UT["sync_utils.erl"]
  SC --> NO["sync_notify.erl"]
```

## Trying it
```bash
cd $ERL_LIBS
git clone git@github.com:rustyio/sync.git
(cd sync; make)
```
Then `sync:go().` in the Erlang console.

## Cost and gotchas
Free, requires Erlang. Announced CPU load of 1 to 2% on the VM. Only one post-hook at a time.

## What it is not
It is not a deployment tool: the author asks not to use it in production. The last push is more than a year old.

## Alternatives
None cited in the README.

## For you
Skip unless you have an Erlang project: only useful to developers in that ecosystem, which is rare in data and ML.
