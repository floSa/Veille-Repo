# ruby/setup-ruby

> GitHub **Action** that installs a prebuilt Ruby in a workflow, for Ruby projects.

## The problem
Compiling Ruby and installing gems on every CI run takes time.

## What it actually does
Downloads a prebuilt Ruby (MRI, JRuby, TruffleRuby) and adds it to PATH, in about five seconds.
With `bundler-cache: true`, runs `bundle install` and caches the gems.
Handles RubyGems and Bundler versions, Linux, macOS and Windows.

## How it is wired
```mermaid
flowchart TD
  AY["action.yml"] --> IX["index.js"]
  IX --> RB["ruby-builder.js"]
  IX --> WI["windows.js"]
  RB --> RV["ruby-builder-versions.json"]
  IX --> RG["rubygems.js"]
  IX --> BU["bundler.js"]
```

## Trying it
No shell command: add `uses: ruby/setup-ruby@v1` with `ruby-version` and `bundler-cache: true` to a workflow.

## Cost and gotchas
Free; GitHub Actions minutes follow the account's quotas. Pinning a commit freezes the available Ruby versions. Self-hosted runners require an environment close to GitHub's.

## What it is not
Not a Ruby version manager for your machine.
It only serves in GitHub Actions CI.

## Alternatives
None named as a competitor; the old `eregon/use-ruby-action` is superseded.

## For you
Skip it unless one of your pipelines contains Ruby: for Python or AI, this action has no use.
