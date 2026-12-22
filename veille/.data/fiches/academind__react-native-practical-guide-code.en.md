# academind/react-native-practical-guide-code

> **Code snapshots** and materials of a React Native course, for the students taking it.

## The problem
While following a course, you get stuck on an error with no point of comparison. You need reference code section by section.

## What it actually does
The `code/` folder contains several project snapshots per course section.
`attachments/` gives the starting files and appendices, `slides/` the PDF slides.
Each snapshot runs separately, mainly to compare with your own work.

## How it is wired
```mermaid
flowchart TD
  RM["README.md"] --> S04["code/04-deep-dive-real-app"]
  A01["attachments/01-getting-started"] --> S04
  A06["attachments/06-navigation"] --> S06["code/06-navigation"]
  S06 --> S07["code/07-redux-context"]
  S07 --> S09["code/09-user-input"]
  S09 --> S12["code/12-native-features"]
```

## Trying it
```bash
npm install
npm start
```
From a snapshot subfolder in `code/`.

## Cost and gotchas
You have to supply the backend URLs (Firebase for example) and API keys yourself. Outdated dependencies may cause errors.

## What it is not
It is not an open source project: redistribution of the materials is forbidden and no licence is declared. Without the course, the content has little value.

## Alternatives
No alternative repository named in the README.

## For you
Of no interest unless you are enrolled in the course: this is mobile development, unrelated to data or MLOps.
