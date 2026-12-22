# ossu/computer-science

> Self-taught **computer science curriculum**, built on online courses, aiming to be equivalent to a university bachelor's degree.

## The problem
Online courses abound but do not form a path: without order or prerequisites, gaps pile up.

## What it actually does
A programme in four stages: introduction, core, a specialisation of your choice and a final project.
Each course shows duration, weekly workload and prerequisites, following the CS 2013 recommendations.
It covers mathematics, systems, algorithms, security, databases and machine learning, with a Discord community.

## How it is wired
```mermaid
flowchart TD
  prereq["Prerequisites"] --> intro["Intro CS"]
  intro --> core["Core CS"]
  core --> advanced["Advanced CS"]
  advanced --> final["Final project"]
  readme["README.md"] --> core
  coursepages["coursepages/**"] --> readme
```
Simplified diagram based on the sheet, with no diagram supplied.

## Trying it
No documented command: you follow the README, with a spreadsheet to copy to estimate your finish date.

## Cost and gotchas
About 2 years at 20 hours a week. Most content is free; some assessments on Coursera or edX are paid.

## What it is not
Not a degree nor a short professional training course. The availability of external courses can change without the programme following right away.

## Alternatives
No alternative repository named in the README.

## For you
Pick the maths, linear algebra or probability modules to fill a specific gap; the whole curriculum is disproportionate if you already practise.
