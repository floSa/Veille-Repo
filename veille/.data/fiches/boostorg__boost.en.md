# boostorg/boost

> **Superproject of the Boost C++ libraries, portable and peer-reviewed, for C++ developers.**

## The problem
The C++ standard library does not cover everything: asynchronous networking, advanced filesystem, metaprogramming. Rewriting these building blocks is risky.

## What it actually does
Gathers many independent libraries under `libs/` (asio, filesystem, json, thread, python, program_options), often header-only. A shared infrastructure builds with B2 or CMake, generates the documentation and tracks regressions on Windows, Linux and macOS. Git submodules link the parts.

## How it is wired
```mermaid
flowchart TD
  boot["bootstrap.sh"] --> build["Jamroot"]
  cmake["CMakeLists.txt"] --> libs["libs/"]
  build --> libs
  tools["tools/"] --> status["status/"]
  status --> libs
  ci["ci.yml"] --> build
  ci --> doc["doc/"]
```

## Trying it
No command documented in the README: it points to www.boost.org to download the current release.

## Cost and gotchas
Free, BSL-1.0 license compatible with commercial use, with no attribution required for binaries. Building everything takes time and cloning goes through submodules. A C++ compiler is needed.

## What it is not
Not an application framework: a collection of libraries you pick from one by one.

## Alternatives
No alternative named in the README.

## For you
Skip in your monitoring: Boost is known and stable, you will reach for it the day a C++ extension requires it.
