# google/gson

> **Java library** converting objects and JSON, including for classes without source code.

## The problem
Serialising arbitrary Java objects to JSON without annotations or hand-written code.

## What it actually does
It offers `toJson()` and `fromJson()`, handles generics and custom representations extensively.
`GsonBuilder` configures the instance, which picks a `TypeAdapter` per type, with streaming read and write.
Modules add adapters (extras, protobuf).

## How it is wired
```mermaid
flowchart TD
  B["GsonBuilder.java"] --> G["Gson.java"]
  G --> A["TypeAdapter.java"]
  A --> R["ReflectiveTypeAdapterFactory.java"]
  A --> T["TypeAdapters.java"]
  R --> J["JsonReader et JsonWriter"]
  P["ProtoTypeAdapter"] --> A
```

## Trying it
```bash
mvn clean verify
```
To use it, add the dependency `com.google.code.gson:gson:2.15.0` (Gradle or Maven).

## Cost and gotchas
Free, Apache-2.0. Java 8 or higher; building requires a JDK 17 to 25.
On Android, reflection causes crashes after obfuscation.

## What it is not
Project in maintenance: fixes, no major new features.
Not suited to Kotlin or Scala; not an officially supported Google product.

## Alternatives
- Kotlin Serialization: code generation, recommended for Android.

## For you
Skip: mature Java serialization but in maintenance, outside a Python-centred data and AI stack.
