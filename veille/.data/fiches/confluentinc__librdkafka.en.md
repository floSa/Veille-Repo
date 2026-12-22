# confluentinc/librdkafka

> Apache Kafka client in C and C++: producer, consumer and administration.

## The problem
Speaking the Kafka protocol with reliable delivery and transactions is too complex to rewrite in every language.

## What it actually does
It implements the protocol: idempotent and transactional producer, group consumer, administration, compression, SSL and SASL, metrics. It serves as the base for clients in other languages, including confluent-kafka-python. Share queues (KIP-932) are in preview.

## How it is wired
```mermaid
flowchart TD
  CFG["configure + mklove"] --> SRC["src - client C"]
  CMK["CMakeLists.txt"] --> SRC
  SRC --> CPP["src-cpp - API C++"]
  NPB["nanopb + opentelemetry"] --> SRC
  TST["tests"] --> SRC
  SRC --> PKG["packaging"]
```

## Trying it
```bash
brew install librdkafka
apt install librdkafka-dev
vcpkg install librdkafka
./configure
make
sudo make install
```

## Cost and gotchas
Free; the README announces the two-clause BSD licence, not identified by GitHub. You need a Kafka broker. SSL, SASL and zstd depend on optional libraries. The CMake build is experimental and unsupported.

## What it is not
It is neither Kafka nor a stream processing engine. No built-in Schema Registry serializer. Use a released version, not `master`.

## Alternatives
- cppkafka: a more idiomatic C++ layer built on top.
- rust-rdkafka: if the project is in Rust.

## For you
Adopt it through confluent-kafka-python for any Kafka pipeline: it is the foundation under that client, so you might as well know its settings.
