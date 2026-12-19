# NeverBlink-OSS/ohi

> Ontology package manager and fast LinkML toolkit, in a single native binary.

## The problem
Finding, versioning and locking ontologies, then converting LinkML schemas, goes through slow and scattered tools.

## What it actually does
`ohi` searches and downloads more than 1000 ontologies from ohi.dev, in several formats, with dependencies and an `ohi.lock.json` lock file. `ohi linkml` validates a schema and converts it (JSON Schema, SHACL, OWL, Pydantic, TypeScript, Neo4j, etc.). The README claims 60 to 180 times faster than LinkML-Python. Libraries for Python, JS, JVM, Rust, C.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.

```mermaid
flowchart TD
  A["Catalogue ohi.dev"] --> B["ohi get et add"]
  B --> C["ohi.yaml"]
  B --> D["ohi.lock.json"]
  E["Schéma LinkML"] --> F["ohi linkml"]
  F --> G["JSON Schema, SHACL, OWL, Pydantic"]
```

## Trying it
```bash
. <(curl -sSfL https://ohi.dev/install.sh)
ohi version
ohi search foaf
ohi get foaf/foaf --format owl-turtle
ohi linkml validate model.yaml
ohi linkml to json-schema model.yaml
```

## Cost and gotchas
Free, Apache-2.0. Read the install script before running it. Check the license of each downloaded ontology.

## What it is not
Not a knowledge graph engine nor an OWL reasoner. The speed figure comes from the README, with no measurement verified here.

## Alternatives
- LinkML-Python: the reference, slower according to the README.

## For you
Keep an eye on it: useful if you model data with LinkML or feed knowledge graphs; a plugin for coding agents exists.
