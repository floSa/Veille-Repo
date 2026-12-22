# briandfoy/PerlPowerTools

> **Unix commands rewritten in pure Perl, for systems that do not provide them.**

## The problem
Some systems do not have the usual Unix tools.
Scripts that rely on them therefore do not run there.

## What it actually does
Provides each classic tool as a Perl script in `bin/`, installed as a Perl module.
Installs with a CPAN client or through `Makefile.PL`.
The tests in `t/` share `common.pl`, and `packer.pl` bundles the scripts into a single file.
Since version 1.046, archives can be verified by GitHub attestation.

## How it is wired
```mermaid
flowchart TD
  P["packer/packer.pl"] --> CAT["bin/cat"]
  LS["bin/ls"]
  SORT["bin/sort"]
  MOD["lib/PerlPowerTools.pm"] --> MK["Makefile.PL"]
  SYM["lib/PerlPowerTools/SymbolicMode.pm"] --> CAT
  CAT --> T["t/cat/cat.t"]
  LS --> T
  SORT --> COMMON["t/lib/common.pl"]
```

## Trying it
```bash
cpan PerlPowerTools
cpanm PerlPowerTools
perldoc PerlPowerTools
```

## Cost and gotchas
Free, but you need Perl and a CPAN client. Without `INSTALL_BASE`, the scripts go into your home directory and the `PATH` must be completed.

## What it is not
It is not a Linux environment: the README itself notes that WSL and other solutions are probably better maintained.
The license is not identified by GitHub.

## Alternatives
The README cites WSL and other solutions, without naming a repository.

## For you
Of no interest if you work on Linux or WSL, which already provide these commands.
