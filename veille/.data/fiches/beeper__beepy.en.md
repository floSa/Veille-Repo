# beeper/beepy

> **Entry point** for Beepy, a small keyboard device based on a Raspberry Pi.

## The problem
Setting up a Raspberry Pi device with a keyboard for messaging requires some configuration.
The README describes nothing more.

## What it actually does
The repository contains very little code.
One script prepares the system for the gomuks Matrix client, another speeds up boot.
The rest is on the product website.

## How it is wired
```mermaid
flowchart TD
  R["README.md"] --> P["raspberrypi/README.md"]
  P --> S["setup.sh"]
  P --> O["optimize_boot.sh"]
  S --> G["gomuks"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
The device has to be bought.
Last push in August 2023.

## What it is not
It is neither standalone software nor the complete hardware documentation.

## Alternatives
No alternative named in the README.

## For you
Skip: nearly empty repository, tied to an old gadget.
