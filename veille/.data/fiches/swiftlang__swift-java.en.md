# swiftlang/swift-java

> **Tools to make Swift and Java call each other.**

## The problem
Linking the two languages means writing JNI code by hand.

## What it actually does
Macros and a `wrap-java` generator to call Java from Swift.
`jextract` generates Java bindings to Swift libraries, in FFM or JNI mode.
SwiftPM plugins run these generators.
Samples show complete round trips.

## How it is wired
```mermaid
flowchart TD
  PJ["Plugins/JExtractSwiftPlugin"] --> JX["Sources/JExtractSwiftLib"]
  PS["Plugins/SwiftJavaPlugin"] --> TL["Sources/SwiftJavaToolLib"]
  TL --> SJ["Sources/SwiftJava"]
  JX --> KC["SwiftKitCore"]
  JX --> KF["SwiftKitFFM"]
  SMP["Samples"] --> PJ
```

## Trying it
```bash
cd Samples/JavaProbablyPrime
./ci-validate.sh
swift test
./gradlew Samples:SwiftJavaExtractFFMSampleApp:run
```

## Cost and gotchas
Swift 6.2 and JDK 25 to build the project; JDK 17+ is enough for JNI mode.
No API stability guarantee before 1.0.

## What it is not
It is not a port of code from one language to the other.
FFM mode does not work on old JVMs or on Android.

## Alternatives
None named in the README.

## For you
Skip: Swift and Java interoperability with no overlap with a data or MLOps stack.
