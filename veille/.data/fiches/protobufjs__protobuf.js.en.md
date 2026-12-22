# protobufjs/protobuf.js

> **JavaScript implementation of Protocol Buffers**, for Node and browsers, without depending on protoc.

## The problem
Exchanging Protobuf in JavaScript with the official toolchain requires protoc and a generation step.

## What it actually does
Loads `.proto` files by reflection, then generates encoders, decoders and converters at runtime.
The `pbjs` CLI produces static code or bundles with TypeScript declarations.
Transport-independent services, ProtoJSON and text format as extensions.

## How it is wired
```mermaid
flowchart TD
  PARSE["src/parse.js"] --> ROOT["src/root.js"]
  ROOT --> GEN["encoder.js, decoder.js"]
  GEN --> IO["reader.js et writer.js"]
  PBJS["cli/pbjs.js"] --> PARSE
  PBJS --> TGT["static-module.js"]
```

## Trying it
```bash
npm install protobufjs
npm install --save-dev protobufjs-cli
npx pbjs -t static-module -w esm -o awesome.js --dts awesome.proto
```

## Cost and gotchas
`encode` does not validate input: use `verify` or `fromObject`.
Unknown fields are discarded by default; bound the size of untrusted inputs. Pin the CDN version.

## What it is not
It is not an RPC server: you have to wire up HTTP or gRPC yourself.
The performance figures are the project's own, to be reproduced on your side.

## Alternatives
The README compares with protoc-gen-js and protoc-gen-es, without naming their repositories.

## For you
Watch it: relevant if a Node service consumes Protobuf messages, for example those of a model server; useless in Python.
