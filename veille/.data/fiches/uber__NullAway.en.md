# uber/NullAway

> Compile-time nullness checker for annotated Java code, for Java teams.

## The problem
`NullPointerException`s are only discovered at runtime, often in production.

## What it actually does
An Error Prone plugin that treats everything as non-null unless annotated `@Nullable`.
Local checks on every build, with an overhead the authors state as under 10%.
Per-framework handlers and library models complete the analysis.

## How it is wired
```mermaid
flowchart TD
  A["annotations Nullable"] --> N["NullAway.java"]
  N --> D["AccessPathNullnessAnalysis"]
  N --> G["GenericsChecks"]
  N --> H["handlers"]
  J["JarInfer"] --> S["StubxWriter"]
  S --> H
```

## Trying it
```bash
cp sample/src/main/java/com/uber/mylib/MyClass.java.buggy sample/src/main/java/com/uber/mylib/MyClass.java
./gradlew build
```

## Cost and gotchas
Free, MIT. Requires JDK 17 or later and Error Prone 2.36.0 or later; Lombok compatibility is best-effort and Android needs configuring.

## What it is not
Does not guarantee the total absence of NPEs, as the authors say.
Does not concern Python.

## Alternatives
Checker Framework and Eradicate are cited, with no repository given.

## For you
Skip unless you maintain Java: nothing for a Python toolchain.
