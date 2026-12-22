# marcoroth/reactionview

> **Makes the HTML and ERB templates of an existing Rails application reactive.**

## The problem
Adding interactivity to Rails often forces you to maintain a second copy of the page on the client side.
ERB markup errors are hard to spot.

## What it actually does
A template declares a state held by the browser, modifies it through an HTML attribute and lets the controller respond.
Relies on `Herb::Engine`, with error overlays, developer tools and per-tag instrumentation.
It combines a Ruby gem and a JavaScript client.

## How it is wired
```mermaid
flowchart TD
  ENTRY["lib/reactionview.rb"] --> CORE["lib/reactionview - config.rb"]
  GEN["lib/generators"] --> CORE
  CORE --> JS["javascript/packages"]
  TESTS["test"] --> CORE
  GEMF["gemfiles"] --> TESTS
```

## Trying it
```bash
bundle add reactionview
bin/rails generate reactionview:install
```

## Cost and gotchas
Free; requires at least Ruby 3.2 and Rails 7.0.
With a JavaScript bundler, the `reactionview` npm package must also be installed.

## What it is not
Not a standalone front-end framework: it only makes sense within Rails.
Does not remove the server: the controller responds when needed.

## Alternatives
None named in the README.

## For you
Skip it: your data and AI profile rarely works in Rails.
