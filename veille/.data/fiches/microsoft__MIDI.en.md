# microsoft/MIDI

> Official Windows **MIDI 1.0 and 2.0 stack**, for music application developers.

## The problem
The old Windows MIDI support ignores MIDI 2.0 and drags along limitations and bugs.

## What it actually does
New service and API, USB MIDI 2.0 driver donated by AMEI, new transports and tools. C++, C# and PowerShell examples, tracing for diagnostics.

## How it is wired
```mermaid
flowchart TD
  INST["src/installers"] --> IN["src/in-box"]
  IN --> PL["src/service-plugins"]
  CPP["samples/cpp-winrt"] --> IN
  CS["samples/csharp-net"] --> IN
  DIAG["diagnostics/trace-logging"] --> IN
  DOC["docs/sdk-reference"] --> IN
```

## Trying it
No documented command; see the releases page and `aka.ms/midi`.

## Cost and gotchas
Free, under MIT. Windows-specific; installation and required versions are in the external documentation.

## What it is not
It is not music software, nor a MIDI Association project.

## Alternatives
None mentioned in the README.

## For you
Ignore: a system audio API with no use in data or AI, outside a music project.
