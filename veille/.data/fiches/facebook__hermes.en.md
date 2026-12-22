# facebook/hermes

> **JavaScript engine** optimised for fast startup of React Native applications.

## The problem
Parsing and compiling JavaScript at launch slows down startup on mobile.

## What it actually does
Compiles code ahead of time into compact bytecode, after analysis and optimisation.
A virtual machine runs it, exposed through the JSI and hermes APIs.
A CLI lets you run a script on its own.
For React Native, precompiled versions are enabled without the sources.

## How it is wired
```mermaid
flowchart TD
  parser["lib/Parser"] --> sema["lib/Sema"]
  sema --> opt["lib/Optimizer"]
  opt --> bc["lib/BCGen"]
  bc --> vm["lib/VM"]
  jsi["API/jsi"] --> api["API/hermes"]
  api --> vm
```

## Trying it
```bash
git clone https://github.com/facebook/hermes.git
cmake -S hermes -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build ./build
echo "'use strict'; function hello() { print('Hello World'); } hello();" | ./bin/hermes
```

## Cost and gotchas
Free, but building requires a C++ toolchain, CMake and Ninja.
Each version targets a precise React Native version: a mismatch can crash the app.

## What it is not
Not a replacement for Node.js on the server side.
Of no direct interest outside React Native, except to study engines.

## Alternatives
None cited in the README.

## For you
Skip: an internal building block of React Native mobile, outside the data and AI field.
