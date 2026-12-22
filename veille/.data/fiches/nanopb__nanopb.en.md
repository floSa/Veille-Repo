# nanopb/nanopb

> **Protocol Buffers in ANSI C** with a small footprint, for microcontrollers and memory-constrained systems.

## The problem
Standard Protobuf implementations are too heavy for a microcontroller.

## What it actually does
A Python generator turns `.proto` files into `.pb.c` and `.pb.h`, compiled with three C files (encode, decode, common). Options go through `.options` files. Integrations for Make, CMake, Bazel, Meson, PlatformIO, Zephyr.

## How it is wired
```mermaid
flowchart TD
  proto[".proto"] --> gen["generator/nanopb_generator.py"]
  gen --> out[".pb.c et .pb.h"]
  out --> enc["pb_encode.c"]
  out --> dec["pb_decode.c"]
  enc --> com["pb_common.c"]
  dec --> com
```

## Trying it
```bash
pip install --upgrade protobuf grpcio-tools
python generator/nanopb_generator.py myprotocol.proto
cd tests
scons
```

## Cost and gotchas
Free, Zlib licence. A source checkout requires Python and `protoc`; binary packages include them.

## What it is not
Not a gRPC implementation, nor meant for servers, where the official library fits better, going by its stated target.

## Alternatives
None named in the README.

## For you
Worth watching if you feed sensor data to a model: a compact format compatible with your Python side.
