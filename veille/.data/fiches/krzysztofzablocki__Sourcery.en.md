# krzysztofzablocki/Sourcery

> **Swift code generator that produces boilerplate from templates, for Apple developers.**

## The problem
In Swift, mocks, equality or hashing are written by hand for each type and drift at the first refactoring.

## What it actually does
Parses the sources with SwiftSyntax and assembles a model of the types.
Applies a Stencil, Swift or EJS template, then writes the generated files.
Used from the command line, with a `.sourcery.yml` file, a `--watch` mode, a Swift Package plugin or a pre-commit hook.

## How it is wired
```mermaid
flowchart TD
  exe["main.swift CLI"] --> src["Sourcery.swift"]
  conf["Configuration.swift"] --> src
  src --> fps["FileParserSyntax.swift"]
  fps --> comp["Composer.swift"]
  comp --> sten["StencilTemplate.swift"]
  tmpl["AutoMockable.stencil"] --> sten
  sten --> gen["Generator.swift"]
```

## Trying it
```bash
brew install sourcery
./bin/sourcery --sources <sources path> --templates <templates path> --output <output path>
```

## Cost and gotchas
Free tool under MIT; the Sourcery Pro editor is a separate product on the Mac App Store.
JS templates are not supported when building with SPM.

## What it is not
Not a tool for languages other than Swift.
Not a resource accessor generator (.xib, .storyboards), a role the README leaves to SwiftGen.

## Alternatives
SwiftGen: complementary, for resource-related code.

## For you
Skip it for data or AI: everything is tied to Swift, with no bridge to a Python pipeline.
