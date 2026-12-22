# lewis6991/async.nvim

> **Structured concurrency** in Lua 5.1 on coroutines, for Neovim plugin authors.

## The problem
Nested callbacks make ordering, errors and cancellation hard to follow.
Background tasks have no clear owner.

## What it actually does
`run` creates tasks; parents wait for their children, errors propagate up, cancellation propagates down.
`wrap` turns a callback function into an asynchronous function.
`iter`, `timeout` and `semaphore` coordinate tasks.
Outside Neovim, you supply the event loop bindings.

## How it is wired
```mermaid
flowchart TD
AS["lua/async.lua"] --> CO["_core.lua"]
CO --> FU["_future.lua"]
CO --> RU["_runtime.lua"]
CO --> ER["_errors.lua"]
AS --> SE["_semaphore.lua"]
TS["test/async_spec.lua"] --> AS
```

## Trying it
No shell command; inside Neovim:
```bash
# lua : vim.pack.add({ 'https://github.com/lewis6991/async.nvim' })
# lua : local async = require('async')
```

## Cost and gotchas
Free, no service.
`detach()` takes a task out of the parent scope: keep it for background work.

## What it is not
Not a threaded scheduler: everything goes through the event loop.
Not an end-user plugin.

## Alternatives
None named in the README.

## For you
Skip it unless you write Neovim plugins; otherwise the concurrency model is just an interesting read.
