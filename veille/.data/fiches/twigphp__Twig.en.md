# twigphp/Twig

> **Template language for PHP, with syntax close to Django and Jinja.**

## The problem
Mixing PHP and HTML makes views unreadable and invites missed escaping.

## What it actually does
According to the code, a loader reads the template, the lexer tokenises it, the parser builds a tree, and the compiler produces PHP that is cached then executed. Extensions add filters and functions, and a sandbox restricts untrusted templates.

## How it is wired
```mermaid
flowchart TD
  env["Environment.php"] --> loader["FilesystemLoader"]
  loader --> lexer["Lexer.php"]
  lexer --> parser["Parser.php"]
  parser --> compiler["Compiler.php"]
  compiler --> cache["src/Cache"]
  cache --> tpl["Template.php"]
  ext["src/Extension"] --> env
```

## Trying it
No command documented in the README: see https://twig.symfony.com/documentation .

## Cost and gotchas
Free, BSD-3-Clause licence. Requires a PHP environment.

## What it is not
Not a web framework, nor a tool usable outside PHP.

## Alternatives
- Jinja: the Python equivalent that inspired the syntax.
- Django: its templates are the other cited source of inspiration.

## For you
Skip: your stack is Python, where Jinja already plays this role.
