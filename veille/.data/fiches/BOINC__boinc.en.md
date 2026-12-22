# BOINC/boinc

> Volunteer computing **platform** distributing tasks across lent computers, for scientific projects.

## The problem
Some scientific computations exceed a laboratory's means, while personal machines sit idle.

## What it actually does
A project server schedules and distributes tasks; a client installed at the volunteer's fetches and runs them.
A graphical manager and an Android application drive the client.
VirtualBox and Docker wrappers make it possible to wrap existing applications.

## How it is wired
```mermaid
flowchart TD
  WEB["html/user et html/ops"] --> SCH["sched"]
  CLT["client"] --> SCH
  GUI["clientgui"] --> CLT
  AND["android/BOINC"] --> CLT
  SMP["samples"] --> CLT
  SCH --> LIB["lib"]
  CLT --> LIB
```

## Trying it
No command documented in the README; it refers to the BOINC site for donating computing power and to the wiki for the rest.

## Cost and gotchas
Free, LGPL-3.0. Hosting a project involves a server and operations work.
Contributors assign their copyright to the University of California.

## What it is not
Neither a cluster nor a compute service for rent: capacity depends on volunteer participation.
Not suited by default to sensitive data.

## Alternatives
None named in the README.

## For you
Keep in mind for massively parallel, non-confidential computations; for everyday ML, a cluster or the cloud remains simpler.
