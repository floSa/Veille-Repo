# gedoor/legado

> **A former Android novel reader, whose content was removed for infringement.**

## The problem
Not documented: the current README no longer describes the tool.

## What it actually does
The README is a notice stating that the project involved acts of infringement, that its content has been removed and that these activities must stop.
The architecture analysis describes an Android reader with a rules engine and a web interface, not confirmed by the README.

## How it is wired
```mermaid
flowchart TD
  UI["Presentation Layer"] --> BIZ["Business Logic"]
  BIZ --> DATA["Data Layer"]
  BIZ --> BOOK["modules/book"]
  BIZ --> RH["modules/rhino"]
  BIZ --> WEB["modules/web"]
```

## Trying it
No documented command.

## Cost and gotchas
Legal risk: the maintainer says he has taken on legal liability.
No license is declared.

## What it is not
It is no longer a project to install or take over.
The diagram may not reflect the current state of the repository.

## Alternatives
None named in the README.

## For you
Skip it: a project withdrawn for legal reasons and unrelated to data.
