# maccman/sprockets-commonjs

> **Ruby gem adding CommonJS modules to Sprockets, for Rails applications.**

## The problem
Sprockets concatenates JavaScript without encapsulation or explicit imports.

## What it actually does
`.module.js` files are wrapped in a `require.define`.
`commonjs.js` must be loaded before the modules.
`require()` calls are not analysed: you also have to declare the dependencies to Sprockets.

## How it is wired
```mermaid
flowchart TD
  C["gemspec"] --> A["sprockets-commonjs.rb"]
  A --> B["commonjs.rb"]
  G["index.html"] --> D["application.js"]
  D --> E["user.module.js"]
  D --> F["program.cjs.js"]
  B --> E
```

## Trying it
No documented shell command: add `gem 'sprockets-commonjs'` to the `Gemfile`.

## Cost and gotchas
Free, but no declared license. Requires Ruby.
No push since 2017.

## What it is not
Not a bundler: no automatic resolution of the dependency graph.
Not suited to current JavaScript tooling.

## Alternatives
None named in the README.

## For you
Skip it: an old, unlicensed Rails tool, unrelated to data.
