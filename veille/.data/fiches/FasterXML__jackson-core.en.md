# FasterXML/jackson-core

> Token-streaming JSON reading and writing, the foundation of Jackson for Java.

## The problem
Loading large JSON documents into memory is expensive and leaves you exposed to abusive input.

## What it actually does
Provides JsonFactory, JsonParser and JsonGenerator in incremental mode, including asynchronous.
Enforces configurable limits (length of numbers and strings, depth).
Serves as the base for the Smile, XML, CSV, YAML, Protobuf and CBOR formats.

## How it is wired
```mermaid
flowchart TD
  TSF["TokenStreamFactory"] --> JF["JsonFactory"]
  JF --> U8["UTF8StreamJsonParser"]
  JF --> UG["UTF8JsonGenerator"]
  JF --> ASY["json/async"]
  U8 --> SYM["ByteQuadsCanonicalizer"]
  U8 --> IO["IOContext"]
  IO --> UT["BufferRecycler"]
```

## Trying it
Maven dependency from the README:
```bash
# <groupId>tools.jackson.core</groupId>
# <artifactId>jackson-core</artifactId>
# <version>3.2.4</version>
```

## Cost and gotchas
Java 17 for version 3, Java 8 for 2.14 and later. Packages change between 2.x and 3.x.
Document size is unlimited by default.

## What it is not
Not object mapping (see Jackson Databind).

## Alternatives
No alternative named in the README.

## For you
Worth watching: relevant only for Java pipelines; in Python it brings nothing.
