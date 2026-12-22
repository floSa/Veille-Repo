# dflydev/dflydev-dot-access-data

> **PHP library** to read and modify nested structures with dot notation.

## The problem
Walking nested arrays in PHP forces you to chain keys and existence checks.
A missing key quickly causes errors or repetitive defensive code.

## What it actually does
The `Data` class offers `get`, `set`, `has`, `append` and `remove` on a path like `a.b.c` or `a/b/c`.
`get` accepts a default value, otherwise throws `MissingPathException`.
`getData` returns a subset, and the object can be used as an array thanks to `ArrayAccess`.

## How it is wired
```mermaid
flowchart TD
  D["src/Data.php"] --> DI["src/DataInterface.php"]
  D --> U["src/Util.php"]
  D --> MP["MissingPathException.php"]
  D --> IP["InvalidPathException.php"]
  MP --> DE["DataException.php"]
  IP --> DE
```

## Trying it
No installation command is documented in the README.

## Cost and gotchas
Free, MIT licence. Requires PHP 7.1 or later; version `1.0` covers PHP 5.3.
Last push in July 2024.

## What it is not
Neither a schema validator nor a query language over JSON.
It is only path-based access on arrays.

## Alternatives
No alternative named in the README.

## For you
Skip it unless you maintain PHP: for a Python data pipeline, it brings nothing.
