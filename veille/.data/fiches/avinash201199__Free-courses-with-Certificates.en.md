# avinash201199/Free-courses-with-Certificates

> **List of free courses** with certificate, also published as a website.

## The problem
Finding free courses that award a certificate means digging through many sites.

## What it actually does
A React site built with Vite displays courses drawn from a JSON file, filterable by category, with favourites, theme and a Gemini assistant.

## How it is wired
```mermaid
flowchart TD
  HT["index.html"] --> MJ["src/main.jsx"]
  MJ --> AP["src/App.jsx"]
  AP --> LY["Layout.jsx"]
  LY --> AL["allcourse.jsx"]
  AL --> JS["allcourses.json"]
  AL --> CF["CategoryFilter.jsx"]
  AP --> GM["geminiClient.js"]
```

## Trying it
No documented command; see the site linked from the README.

## Cost and gotchas
The free-certificate conditions depend on each provider and may have changed. Last push more than a year ago.

## What it is not
Neither a training body nor an evaluated selection: course quality is not judged.

## Alternatives
None cited in the README.

## For you
Skip: generalist certificates carry little weight against concrete projects in data and AI.
