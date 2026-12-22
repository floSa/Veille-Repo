# 0xAX/linux-insides

> A work-in-progress **book** on the internals of the Linux kernel, for readers who know C and assembly.

## The problem
The kernel is hard to understand from the code alone.
A reading thread from boot to internal mechanisms is often missing.

## What it actually does
Markdown chapters: boot, initialization, interrupts, system calls, timers, synchronization, memory, cgroups.
`SUMMARY.md` sets the reading order, and scripts check the code snippets.
Translations exist, which may diverge from the original.
The update to recent kernels is in progress: only the boot part is current (v7.2.0).

## How it is wired
```mermaid
flowchart TD
  R["README.md"] --> S["SUMMARY.md"]
  S --> B["Booting"]
  B --> I["Initialization"]
  I --> IT["Interrupts"]
  I --> MM["MM"]
  C["check_code_snippets.py"] --> S
```

## Trying it
No command documented: you read the chapters from the table of contents.

## Cost and gotchas
Free. Knowledge of assembly and C required.
Licence not recognised by GitHub: check before republishing excerpts.

## What it is not
Not an up-to-date reference: most chapters are waiting for a review, the series having started at kernel 3.18.
Not a Linux administration course.

## Alternatives
None named in the README.

## For you
Worth consulting to understand cgroups or memory when a training container misbehaves, keeping the date of the chapters in mind.
