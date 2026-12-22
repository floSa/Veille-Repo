# yahoo/CMAK

> **Web interface** for administering Apache Kafka clusters, formerly Kafka Manager.

## The problem
Managing topics, partitions and reassignments from the command line across several clusters is laborious.

## What it actually does
Inspects brokers, topics, consumers and offsets of several clusters.
Creates and modifies topics, triggers leader elections and partition reassignments.
Akka actors read the state via ZooKeeper and JMX; LDAP authentication is possible.

## How it is wired
```mermaid
flowchart TD
  R["conf/routes"] --> C["controllers/Topic.scala"]
  C --> KM["KafkaManager.scala"]
  KM --> CMA["ClusterManagerActor.scala"]
  CMA --> ST["KafkaStateActor.scala"]
  CMA --> CMD["KafkaCommandActor.scala"]
  ST --> JMX["KafkaJMX.scala"]
```

## Trying it
```bash
./sbt clean dist
bin/cmak -Dconfig.file=/path/to/application.conf -Dhttp.port=8080
```

## Cost and gotchas
Java 11+ and ZooKeeper are mandatory. Advertised Kafka versions: 0.8 to 0.11 only.
Without SSL, credentials travel in clear text.

## What it is not
Not compatible with recent Kafka according to the README, nor actively maintained: last push in 2023.

## Alternatives
No alternative named in the README.

## For you
Skip it for a new project, because of the ZooKeeper dependency and the old versions targeted.
