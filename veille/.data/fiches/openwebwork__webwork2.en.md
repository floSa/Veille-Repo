# openwebwork/webwork2

> **Online homework system for mathematics and science courses, on the instructor side.**

## The problem
Creating and grading math exercises by hand for large classes is laborious.

## What it actually does
Perl application on Mojolicious that serves homework and grades it online.
A library of more than 30,000 problems comes with it (OPL).
Configurable LTI and CAS authentication.

## How it is wired
```mermaid
flowchart TD
  M["Mojolicious/WeBWorK.pm"] --> W["lib/WeBWorK.pm"]
  W --> C["ContentGenerator"]
  C --> L["system.html.ep"]
  W --> MC["modelCourse"]
  D["Dockerfile"] --> DC["docker-compose.dist.yml"]
  DC --> M
```

## Trying it
No command documented in the README; see the installation manuals on the wiki.

## Cost and gotchas
Free; license to be checked. Hosting a server requires administration (Perl, Docker).

## What it is not
Not a full LMS.
The README gives no installation instructions.

## Alternatives
None named in the README.

## For you
Skip unless you teach: the library of statistics problems can then be useful.
