# confluentinc/confluent-kafka-go

> **Go client** for Apache Kafka and the Confluent platform, built on librdkafka.

## The problem
Writing a reliable Kafka client means handling many recovery and consumer group cases. Redoing it per language is error-prone.

## What it actually does
Wraps the C library librdkafka through cgo and provides a producer, a balanced consumer and an admin API.
The Avro, JSON and Protobuf serializers validate messages against Schema Registry.
CEL rules and encryption apply at serialization.
Prebuilt librdkafka binaries are included.

## How it is wired
```mermaid
flowchart TD
  PROD["kafka/producer.go"] --> GLUE["kafka/glue_rdkafka.h"]
  CONS["kafka/consumer.go"] --> GLUE
  GLUE --> VEN["librdkafka_vendor"]
  SER["serializing_producer.go"] --> SERDE["schemaregistry/serde"]
  SERDE --> SR["schemaregistry_client.go"]
  SR --> RULES["schemaregistry/rules"]
```

## Trying it
```bash
go get -u github.com/confluentinc/confluent-kafka-go/v2/kafka
go build ./...
```

## Cost and gotchas
You need a Kafka broker, and Schema Registry for validated serialization. `CGO_ENABLED=0` is impossible. The supplied binaries lack GSSAPI/Kerberos, and Alpine requires `-tags musl`. Commercial support is from Confluent.

## What it is not
It is not a client written in pure Go. It is not a Kafka server. Cross and static compilation need care because of glibc.

## Alternatives
No Go alternative named in the README, only the same vendor's Python and .NET clients.

## For you
Remember it if a Go pipeline has to talk to Kafka with controlled schemas; in Python, the sibling client `confluent-kafka-python` concerns you more.
