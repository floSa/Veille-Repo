# google/flatbuffers

> **Serialization format** readable without deserialization, for memory-conscious developers.

## The problem
Parsing an entire message to read one field costs time and memory.

## What it actually does
You describe the data in a `.fbs` schema, then `flatc` generates the code per language.
Fields are read directly from the buffer.
Forward and backward compatibility is ensured across schema versions and languages.

## How it is wired
```mermaid
flowchart TD
  S["schéma .fbs"] --> C["src - flatc"]
  C --> CPP["include/flatbuffers"]
  C --> PY["python/flatbuffers"]
  C --> R["rust/flatbuffers"]
  C --> J["java/src"]
  G["goldens"] --> C
```

## Trying it
```bash
cmake -G "Unix Makefiles"
make -j
./flatc --cpp --rust monster.fbs
```

## Cost and gotchas
Free, but `flatc` has to be compiled. Version numbers are dates, not SemVer.

## What it is not
Neither a tabular nor an analytical format.
Writing via a builder is less ergonomic than JSON.

## Alternatives
No alternative named in the README.

## For you
Keep an eye on it: useful for low-latency inference messages, with Parquet remaining the choice for data.
