# emqx/emqx

> **Clustered MQTT broker** to connect devices and route their messages to other systems.

## The problem
Ingesting messages from a very large number of sensors and distributing them to databases and queues is complex.

## What it actually does
Accepts MQTT and other protocols (CoAP, MQTT-SN, LwM2M, QUIC), authenticates and routes publications.
A SQL rule engine transforms and exports to Kafka, PostgreSQL, ClickHouse and others.
Durable queues, schema registry, dashboard, Prometheus and OpenTelemetry.

## How it is wired
```mermaid
flowchart TD
  LS["emqx_listeners.erl"] --> CH["emqx_channel.erl"]
  CH --> BR["emqx_broker.erl"]
  BR --> RT["emqx_router.erl"]
  BR --> RE["emqx_rule_runtime.erl"]
  RE --> BG["emqx_bridge_v2.erl"]
  RT --> DS["emqx_ds.erl"]
  GW["emqx_gateway.erl"] --> BR
```

## Trying it
```bash
docker run -d --name emqx -p 1883:1883 -p 8083:8083 -p 8084:8084 -p 8883:8883 -p 18083:18083 emqx/emqx-enterprise:latest
```

## Cost and gotchas
BSL 1.1 licence since 5.9: read the terms before production. Compiling requires EMQX's Erlang/OTP fork.

## What it is not
No longer an open source edition in the usual sense.
Not a replacement for Kafka for long history.

## Alternatives
No alternative repository named in the README.

## For you
Watch if you feed models with sensor data, as the gateways are useful, but the BSL requires a check.
