# freeCodeCamp/freeCodeCamp

> **Free learning platform** for coding, with interactive exercises and certifications, for adults changing careers.

## The problem
Learning to program requires an ordered path, immediate practice and proof of level, often reserved for paid training.

## What it actually does
The repository contains the code and curriculum of freeCodeCamp.org: lessons, workshops, quizzes, projects and exams.
Certifications in web, JavaScript, Python, relational databases, back end and APIs, plus language tracks in beta.
The client runs Python in a browser worker; an API handles authentication, challenges, exams, certificates and donations.

## How it is wired
```mermaid
flowchart TD
  curriculum["file-handler.ts : programme"] --> lesson["show.tsx : leçons"]
  learner(("Learner")) --> lesson
  lesson --> python["python-worker.ts"]
  server["server.ts"] --> app["app.ts"]
  app --> challenge["challenge.ts"]
  app --> cert["certificate.ts"]
  app --> db[("prisma.ts")]
```

## Trying it
No command documented in the README: the service runs online at freeCodeCamp.org.

## Cost and gotchas
Free, funded by donations. Each certification requires 5 projects then an exam; plagiarism leads to revocation.

## What it is not
It is not a turnkey training engine to install for your team: the README does not explain self-hosting. The data and machine learning curriculum is not detailed there.

## Alternatives
No alternative repository named in the README.

## For you
Useful for brushing up on Python, SQL or APIs, or to recommend to a beginner; too introductory to move an experienced MLOps profile forward.
