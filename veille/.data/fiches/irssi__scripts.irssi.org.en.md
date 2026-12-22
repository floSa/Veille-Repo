# irssi/scripts.irssi.org

> **Repository of scripts for the Irssi IRC client, published on scripts.irssi.org.**

## The problem
Scattered Irssi extensions are hard to find and check.

## What it actually does
Gathers Perl and Python scripts in `scripts`.
Scripts in `_testing` check them and extract their metadata.
A Jekyll site publishes them as a catalogue.

## How it is wired
```mermaid
flowchart TD
  PL["scripts/*.pl"] --> RT["run-test.zsh"]
  RT --> REP["script_check_report.markdown"]
  US["update-scripts-yaml.pl"] --> DAT["_data/scripts.yaml"]
  DAT --> IDX["index.html"]
  LAY["_layouts/default.html"] --> IDX
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free; Irssi is needed.
No license declared for the repository: check each script's.

## What it is not
Not the Irssi client.
The README only covers version numbering.

## Alternatives
None named in the README.

## For you
Skip: IRC scripts, no data use.
