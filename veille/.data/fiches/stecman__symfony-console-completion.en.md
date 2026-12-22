# stecman/symfony-console-completion

> **Bash and zsh completion** for PHP applications built with Symfony Console.

## The problem
Without completion, the user of a PHP command must remember command and option names.

## What it actually does
`CompletionCommand` generates a shell hook that calls the application back on each tab press. With no configuration it completes commands and options; custom values are possible.

## How it is wired
```mermaid
flowchart TD
  cmd["CompletionCommand.php"] --> hook["HookFactory.php"]
  cmd --> handler["CompletionHandler.php"]
  handler --> ctx["CompletionContext.php"]
  handler --> iface["CompletionInterface.php"]
  handler --> aware["CompletionAwareInterface.php"]
```

## Trying it
```bash
composer require stecman/symfony-console-completion
source <([program] _completion --generate-hook)
```

## Cost and gotchas
The current version requires Symfony 6 and PHP 8; otherwise use 0.11.0. Few further changes to expect.

## What it is not
It is no longer the recommended choice: the author advises Symfony Console's native completion.

## Alternatives
Symfony Console's native completion: preferable according to the author for long-term maintenance.

## For you
Skip: a PHP library that its own author advises against for a new project.
