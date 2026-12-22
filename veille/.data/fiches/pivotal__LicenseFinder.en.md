# pivotal/LicenseFinder

> **Command-line tool** that inventories the licenses of a project's dependencies and flags unapproved ones.

## The problem
A dependency under a forbidden license can enter a project without anyone seeing it.
Checking it by hand at every update is not sustainable.

## What it actually does
It queries package managers (pip, npm, bundler, maven, go mod, cargo, conda and others) and identifies each dependency's license.
Approvals are recorded in `doc/dependency_decisions.yml`, to be version-controlled.
It exits with an error if unapproved dependencies remain, and produces text, CSV, HTML or Markdown reports.

## How it is wired
```mermaid
flowchart TD
  a["bin/license_finder"] --> b["cli/main.rb"]
  b --> d["scanner.rb"]
  d --> e["package_managers/npm.rb"]
  e --> i["license_aggregator.rb"]
  h["decisions.rb"] --> i
  i --> j["reports/html_report.rb"]
```

## Trying it
```bash
gem install license_finder
license_finder
license_finder approvals add awesome_gpl_gem
```

## Cost and gotchas
Free, but requires Ruby 2.6 or later and the project's package managers installed (or the `dlf` Docker script).
The repository is archived: no more fixes to expect.

## What it is not
It is neither a vulnerability scanner nor legal advice.
Detection depends on package metadata, and some licenses come out as "unknown".

## Alternatives
Not documented: the README names no competitor.

## For you
Skip it for a new pipeline, because the repository is archived; the idea of blocking CI on an unapproved license is still worth reusing.
