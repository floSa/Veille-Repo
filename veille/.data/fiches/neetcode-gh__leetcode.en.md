# neetcode-gh/leetcode

> **NeetCode's LeetCode solutions** in many languages, for interview preparation.

## The problem
After an exercise, you lack a reference solution in your language.

## What it actually does
One folder per language, files named after the problem number and title.
Articles and hints in Markdown.
Node scripts regenerate the coverage table and the data for the neetcode.io site.
Coverage varies by language.

## How it is wired
```mermaid
flowchart TD
  PY["python"] --> TAB["updateCompletionTable.js"]
  ART["articles"] --> TAB
  CPP["cpp"] --> SITE["updateSiteData.js"]
  SITE --> VER["verifySiteData.js"]
  TAB --> README["README.md"]
  VER --> DATA[".problemSiteData.json"]
```

## Trying it
No command documented in the README: browse the files or the NeetCode.io site.

## Cost and gotchas
Free (MIT). Reading the solution too early defeats the purpose of the exercise.

## What it is not
It is not a full algorithms course or a code judge.
Some cells of the table are empty.

## Alternatives
None named in the README.

## For you
Worth watching: useful for preparing a technical interview in Python, of no day-to-day interest.
