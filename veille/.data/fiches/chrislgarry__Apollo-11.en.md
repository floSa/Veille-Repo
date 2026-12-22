# chrislgarry/Apollo-11

> **Transcribed source code** of the Apollo 11 guidance computer, of historical value.

## The problem
The original guidance code existed only on paper listings, hard to consult.

## What it actually does
Two programs in AGC assembly: Comanche055 for the command module and Luminary099 for the lunar module.
Contributions fix the discrepancies between the transcription and the scans.
The README states it is in the public domain.

## How it is wired
```mermaid
flowchart TD
  cm["Comanche055/MAIN.agc"] --> exec["EXECUTIVE.agc"]
  lm["Luminary099/MAIN.agc"] --> exec
  exec --> interp["INTERPRETER.agc"]
  exec --> wait["WAITLIST.agc"]
  lm --> landing["THE_LUNAR_LANDING.agc"]
  lm --> ascent["ASCENT_GUIDANCE.agc"]
```
Simplified diagram based on the description, with no diagram provided.

## Trying it
No command documented here: compilation goes through Virtual AGC and the yaYUL assembler.

## Cost and gotchas
Free. GitHub does not identify the license, the README says it is public domain.

## What it is not
Not software to run as is nor a reusable base. The links between modules in the diagram have not been checked in the code.

## Alternatives
- rburkey2005/virtualagc: to compile and simulate these programs.

## For you
A computing history curiosity, with no application to your job.
