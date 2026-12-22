# seanprashad/leetcode-patterns

> **List of LeetCode questions** sorted by pattern, to prepare for technical interviews.

## The problem
Solving questions at random leads to poor progress.

## What it actually does
Groups problems by theme and lists the structures and algorithms to know.
A web app displays the list, updated through the LeetCode API, with progress and notes stored locally and then synced.
Java solutions on a dedicated branch.

## How it is wired
```mermaid
flowchart TD
  CR["update_questions.py"] --> Q["questions.json"]
  Q --> QT["QuestionsTable.tsx"]
  QT --> ST["storage.ts"]
  ST --> SY["sync.ts"]
  SY --> SB["supabase.ts"]
```

## Trying it
No command documented; visit seanprashad.com/leetcode-patterns.

## Cost and gotchas
Some questions require LeetCode Premium.

## What it is not
Not an algorithms course.
The solutions are in Java, not Python.

## Alternatives
None named in the README.

## For you
Keep an eye on it: only pull it out before an interview with a coding test.
