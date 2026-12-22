# woowacourse/java-http

> **A Korean exercise in implementing a mini Tomcat** in Java, for the students of a training course.

## The problem
HTTP, servlets and concurrency stay theoretical until you have written a server.

## What it actually does
Offers learning tests on files, HTTP caching and threads in study.
Then has you implement a web server in tomcat.
The assignments are given by the course platform.

## How it is wired
```mermaid
flowchart TD
  G1["settings.gradle"] --> E1["study/build.gradle"]
  G1 --> T1["tomcat/build.gradle"]
  E1 --> E3["tests File et I/O"]
  E1 --> E4["tests thread"]
  T1 --> T2["tomcat/src"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
JDK required. Content in Korean, and the assignments point to an LMS whose access is not documented.

## What it is not
It is not a production-ready server.
It is not a complete self-study course.

## Alternatives
No alternative named in the README.

## For you
Skip: a Java exercise in Korean, far from a data or MLOps profile.
