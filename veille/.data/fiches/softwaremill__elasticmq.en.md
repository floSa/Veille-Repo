# softwaremill/elasticmq

> **In-memory message queue** compatible with Amazon SQS, for local testing and development.

## The problem
Testing code that uses SQS forces you to go through AWS, with credentials, network and a bill.

## What it actually does
Implements part of the SQS REST API: FIFO queues, delays, visibility, dead-letter queues.
Runs standalone, under Docker or embedded in a JVM application.
Optional persistence in a configuration file or H2 database.
Web monitoring interface and `/health` endpoint.

## How it is wired
```mermaid
flowchart TD
  D4["docker-compose.yaml"] --> D2["native-server"]
  D4 --> UI["ui/app"]
  D2 --> B1["rest/rest-sqs"]
  UI --> B1
  B1 --> A1["core"]
  C3["persistence-sql"] --> C1["persistence-core"]
  C1 --> A1
```

## Trying it
```bash
docker compose up
# API sur le port 9324, interface sur http://localhost:3000
```

## Cost and gotchas
Free (Apache-2.0). Without persistence enabled, messages disappear on restart.
Queue URLs depend on `node-address`; the interface pointed at a real AWS generates billed calls.

## What it is not
Not the whole SQS API, only a subset.
No documented replication, and a message can be delivered twice.

## Alternatives
- Amazon SQS: the managed service, for production in AWS.

## For you
Adopt for testing pipelines that consume SQS: boto3 is enough to point at it, without an AWS account.
