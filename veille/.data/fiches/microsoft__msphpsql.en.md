# microsoft/msphpsql

> Official Microsoft PHP **extensions** to read and write SQL Server and Azure SQL.

## The problem
PHP does not natively talk to SQL Server without a dedicated driver.

## What it actually does
Provides SQLSRV (procedural interface) and PDO_SQLSRV (PDO interface). Both rely on Microsoft's ODBC driver and share the code in `source/shared`.

## How it is wired
```mermaid
flowchart TD
  SH["source/shared"] --> S1["source/sqlsrv"]
  SH --> S2["source/pdo_sqlsrv"]
  BD["buildscripts/builddrivers.py"] --> S1
  BD --> S2
  S1 --> T["test/functional"]
  S2 --> T
```

## Trying it
No documented command: download the compiled extensions from the Releases page, then add `extension=php_sqlsrv.dll` to `php.ini`.

## Cost and gotchas
Requires PHP 8.3 to 8.5 and ODBC driver 17 or 18. The thread-safe version must match the web server; SQL Server may be paid.

## What it is not
Neither a database server nor an ORM. Only useful for PHP applications.

## Alternatives
not documented

## For you
Ignore unless you have a PHP application connected to SQL Server: in data and AI, you go through the Python drivers instead.
