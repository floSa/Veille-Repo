# apache/fory

> **Multi-language binary serialization library** for exchanging objects between services.

## The problem
Exchanging objects between Java, Python or Go imposes heavy schemas, and `pickle` remains Python only.

## What it actually does
Serializes dataclasses, Java classes and Go or Rust structs directly, including shared references and cycles.
Native and cross-language modes, plus a row format for reading one field without rebuilding everything.
A `.fdl` schema compiler generates the native objects.

## How it is wired
```mermaid
flowchart TD
  EX["fichiers .fdl"] --> CO["fory_compiler"]
  CO --> J["java/fory-core"]
  CO --> P["python/pyfory"]
  CO --> R["rust/fory-core"]
  J --> JF["java/fory-format"]
  IT["integration_tests"] --> P
```

## Trying it
```bash
pip install pyfory
pip install "pyfory[format]"
pip install fory-compiler
foryc tree.fdl --lang java,python,rust --output ./generated
```

## Cost and gotchas
Free. For untrusted data, keep type registration enabled.
All peers must share type identity, mode and schema.

## What it is not
Not a readable format nor an analytical storage format.
Throughput figures come from the project's own benchmarks.

## Alternatives
No repository named; the README compares itself to Kryo, Hessian and pickle.

## For you
Keep an eye on it for passing objects between Python and the JVM in a pipeline, after measuring on your data.
