# rbenv/rbenv

> Per-project Ruby **version manager**, for developers on Unix-like systems.

## The problem
Several Ruby projects require different versions on the same machine.
Without a tool, you run the code with the wrong interpreter.

## What it actually does
It places shims at the front of the PATH that intercept `ruby`, `gem` or `bundler`.
The version is read from the project's `.ruby-version` file, otherwise from the global version.
Installing Ruby goes through the ruby-build plugin.
Bash hooks and plugins let you extend the behavior.

## How it is wired
```mermaid
flowchart TD
  BIN["bin/rbenv"] --> LX["libexec/rbenv"]
  LX --> LOC["rbenv-local"]
  LOC --> VF["rbenv-version-file"]
  VF --> VN["rbenv-version-name"]
  VN --> EX["rbenv-exec"]
  EX --> WH["rbenv-which"]
  EX --> HK["rbenv.d/exec/gem-rehash.bash"]
```

## Trying it
```bash
brew install rbenv
rbenv init
rbenv install 3.1.2
rbenv local 3.1.2
```

## Cost and gotchas
Free. Compiling Ruby requires a build toolchain and its libraries.
Debian and Ubuntu packages are flagged as outdated: prefer git.

## What it is not
It is not a Ruby package manager or a dependency isolator.
`rbenv install` is not provided out of the box.

## Alternatives
The README points to a comparison wiki page without naming a repo.

## For you
Skip unless you have a Ruby project: for a data or AI profile, it adds nothing to a Python workflow.
