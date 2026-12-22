# eclipse-mosquitto/mosquitto

> Lightweight **MQTT broker** with C and C++ client libraries, for IoT.

## The problem
Sensors and applications need to exchange messages without knowing each other's addresses.

## What it actually does
Implements the MQTT 5.0, 3.1.1 and 3.1 server.
Provides `mosquitto_pub`, `mosquitto_sub`, `mosquitto_rr` and tools for password and broker administration.
Plugins add authentication and dynamic security.
Persistence relies on sqlite3, optionally.

## How it is wired
```mermaid
flowchart TD
  ext["External MQTT Clients"] --> net["Network I/O (src)"]
  net --> proto["Protocol Parsing"]
  proto --> sec["Security/Authentication"]
  sec --> route["Message Routing"]
  route --> persist["Persistence Layer"]
  route --> plug["plugins/"]
  tools["apps/ et lib/"] --> net
```

## Trying it
```bash
mosquitto
mosquitto_sub -t 'test/topic' -v
mosquitto_pub -t 'test/topic' -m 'hello world'
mosquitto -c /path/to/mosquitto.conf
```

## Cost and gotchas
Free. Without configuration, access is anonymous and limited to the local machine; to open it up you must define a listener and authentication.
Building: cJSON required, `make` or `cmake`.

## What it is not
Not a replayable event log like a streaming platform.
No dashboard or message processing.

## Alternatives
None cited in the README.

## For you
The choice to know if an ML project consumes sensor data: it feeds an ingestion pipeline at low cost; outside IoT, irrelevant.
