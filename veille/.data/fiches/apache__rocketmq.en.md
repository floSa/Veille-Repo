# apache/rocketmq

> **Distributed messaging and streaming platform** in Java, for high-throughput systems.

## The problem
Decoupling services with ordered, transactional and replayable messages is hard to build yourself.

## What it actually does
NameServer handles route discovery, brokers persist messages in a CommitLog.
Publish, subscribe, request-reply, transactional messages, FIFO order, replay by time or offset.
gRPC, MQTT and JMS proxy, with authentication and SQL filtering.

## How it is wired
```mermaid
flowchart TD
  C["clients Java"] --> N["NameServer"]
  C --> B["BrokerController"]
  B --> N
  B --> M["DefaultMessageStore"]
  M --> L["CommitLog"]
  P["Proxy"] --> B
  K["Controller"] --> B
```

## Trying it
```bash
nohup sh mqnamesrv &
nohup sh mqbroker -n localhost:9876 &
docker run -it --net=host apache/rocketmq ./mqnamesrv
```

## Cost and gotchas
Free under Apache-2.0. JDK 8 or later, several processes to operate in a cluster; Kubernetes through a separate operator.

## What it is not
Not a full stream computing engine nor a database.
A single test broker is not a high-availability setup.

## Alternatives
not documented

## For you
Keep an eye on it: a solid option for feeding real-time pipelines, worth choosing only if the ecosystem is already Java.
