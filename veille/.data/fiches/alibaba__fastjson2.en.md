# alibaba/fastjson2

> **JSON library for Java and Kotlin**, with a binary format, successor to FASTJSON.

## The problem
Serialising large volumes of JSON on the JVM costs time, and the first version of FASTJSON raised security concerns related to AutoType.

## What it actually does
Reads and writes JSON and binary JSONB.
Extracts fields partially through JSONPath (SQL:2016) and validates JSON Schema.
Disables AutoType by default.
Offers a v1 compatibility layer and Spring extensions.

## How it is wired
```mermaid
flowchart TD
  CORE["core/src"] --> COMPAT["fastjson1-compatible"]
  CORE --> KT["kotlin/src"]
  CORE --> EXT["extension/src"]
  EXT --> S6["extension-spring6"]
  CORE --> BM["benchmark/src"]
```

## Trying it
No documented shell command: add the Maven or Gradle dependency.
```groovy
implementation 'com.alibaba.fastjson2:fastjson2:2.0.66'
```

## Cost and gotchas
Free, JDK required. When migrating from v1, default values change and compatibility is not guaranteed at 100%.
824 open issues.

## What it is not
Not a transparent replacement for fastjson 1.x without testing.
The speed gains claimed over Jackson or Gson come from the author.

## Alternatives
No alternative repository named; the README compares with Jackson, Gson and org.json.

## For you
Skip: useful only on the Java services side; in Python data it has no direct use.
