# remzi-arpacidusseau/ostep-projects

> **Lab projects** from an operating systems course, for students and self-learners.

## The problem
Understanding processes, memory and concurrency by reading alone stays abstract.
You need progressive exercises, with tests to check your code.

## What it actually does
Offers C projects on Linux: Unix utilities, shell, memory allocator, web server, MapReduce, file system checker.
Also offers modifications of the xv6 teaching kernel: lottery scheduling, virtual memory, kernel threads.
Some projects have test scripts; not all are covered yet.

## How it is wired
```mermaid
flowchart TD
  R["README.md"] --> A["initial-utilities/"]
  R --> D["processes-shell/"]
  R --> G["INSTALL-xv6.md"]
  G --> H["initial-xv6/"]
  L["tester/run-tests.sh"] --> M["processes-shell/test-wish.sh"]
  D --> M
```

## Trying it
```bash
git clone https://github.com/remzi-arpacidusseau/ostep-projects
cd ostep-projects/initial-utilities/wcat
gcc -o wcat wcat.c -Wall
./test-wcat.sh
```

## Cost and gotchas
Free; you need gcc and, for the kernel projects, to install xv6 by following the provided notes.
No license declared: reusing the assignments is not permitted by default.

## What it is not
Not solutions: the code to write is yours.
Test coverage is announced as incomplete and the last push dates from July 2024.

## Alternatives
Not documented in the README.

## For you
Skip it unless you want to fill gaps in systems basics: useful for general culture, with no direct contribution to data or MLOps pipelines.
