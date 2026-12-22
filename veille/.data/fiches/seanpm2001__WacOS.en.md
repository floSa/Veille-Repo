# seanpm2001/WacOS

> **Linux distribution project** imitating Apple systems, still at the concept stage.

## The problem
Getting macOS ergonomics requires Apple hardware.
The project aims to approximate it on other machines.

## What it actually does
According to the README, no alpha or final release exists and no architecture is supported.
The tree juxtaposes folders per variant and copies of third-party languages.
Several sub-projects are announced as non-functional.

## How it is wired
```mermaid
flowchart TD
  bas["Basys/"] --> osx["WacOS_X/"]
  bas --> tv["WacTVOS/"]
  prog["Programs/"] --> osx
  py["Python/CPython/"] --> prog
  man["ManPages/"] --> osx
```
Logical links only, not verified as dependencies.

## Trying it
No command documented.

## Cost and gotchas
Free, but there is nothing to install that works. Machine translations and partly outdated links.
Last push in 2025.

## What it is not
Not a usable operating system.
Not an official Apple port.

## Alternatives
None presented as such in the README.

## For you
Skip: a non-functional concept, nothing to test or reuse.
