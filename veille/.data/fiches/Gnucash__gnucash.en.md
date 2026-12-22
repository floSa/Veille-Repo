# Gnucash/gnucash

> **Double-entry accounting** for individuals and small businesses, a cross-platform desktop application.

## The problem
Keeping reliable accounts with a spreadsheet does not guarantee that entries balance.

## What it actually does
Manages accounts and transactions with an engine in `libgnucash/engine`.
Offers a GTK interface, Scheme reports and import of QIF files.
Optionally fetches stock and currency quotes through Perl.
Python and Guile bindings exist.

## How it is wired
```mermaid
flowchart TD
  CLI["gnucash-cli.cpp"] --> ENG["libgnucash/engine"]
  RPT["gnucash/report"] --> ENG
  IMP["gnucash/import-export"] --> ENG
  BND["bindings python et guile"] --> ENG
  ENG --> BKE["libgnucash/backend"]
```

## Trying it
```bash
gnucash --help
gnc-fq-update
make DESTDIR=/tmp/staging install
```

## Cost and gotchas
Binaries available (including Flatpak); building requires CMake, the GNOME libraries, libxml2 and SWIG.
Licence to be checked.

## What it is not
Not an online service or payroll software.
Online quotes require additional Perl modules.

## Alternatives
No alternative named in the README.

## For you
Skip: a financial management tool; the Python bindings only matter for analysing your own accounts.
