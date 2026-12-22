# tj/commander.js

> **Node.js library** for command-line parsing, for developers of JavaScript tools.

## The problem
Reading `process.argv` by hand forces you to rewrite validation, errors and help.
Subcommands make it all worse.

## What it actually does
You declare options, arguments and subcommands, and the library parses them.
It rejects unknown options, suggests the closest one and generates help.
Handles required and variadic options, default values, lifecycle hooks, subcommands as separate executables.

## How it is wired
```mermaid
flowchart TD
  IX["index.js"] --> CO["lib/command.js"]
  CO --> OP["lib/option.js"]
  CO --> AR["lib/argument.js"]
  CO --> HE["lib/help.js"]
  CO --> ER["lib/error.js"]
  CO --> SS["lib/suggestSimilar.js"]
```

## Trying it
```bash
npm install commander
node split.js -s - --first a-b-c
```

## Cost and gotchas
No cost. An option with a mandatory value swallows the next argument, even if it starts with a dash.
Settings added to the parent after a subcommand is created are not inherited.

## What it is not
Not an application framework nor an interactive interface tool.
No use outside Node.

## Alternatives
No alternative named in the README.

## For you
Worth watching: only useful for a CLI in JavaScript; in Python you have no use for it.
