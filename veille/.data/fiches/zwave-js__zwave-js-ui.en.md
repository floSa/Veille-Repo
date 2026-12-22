# zwave-js/zwave-js-ui

> **A Z-Wave control panel and MQTT gateway for home automation.**

## The problem
Driving and troubleshooting a Z-Wave network without an interface is laborious.
Devices remain isolated from the rest of the house.

## What it actually does
Adds, removes and configures nodes, updates their firmware.
Publishes devices to an MQTT broker.
Displays the mesh and logs, and backs up the controller memory.
Integrates with Home Assistant, Domoticz, OpenHAB and others.

## How it is wired
```mermaid
flowchart TD
  A["api/app.ts"] --> Z["api/lib/ZwaveClient.ts"]
  A --> SM["api/lib/SocketManager.ts"]
  Z --> G["api/lib/Gateway.ts"]
  G --> M["api/lib/MqttClient.ts"]
  SM --> F["src/main.js"]
  F --> CP["src/views/ControlPanel.vue"]
  D["docker/Dockerfile"] --> A
```

## Trying it
No command documented in the README; see the project documentation.

## Cost and gotchas
You need a Z-Wave controller and, for the gateway, an MQTT broker.

## What it is not
It is not a complete home automation system with advanced automations.
It does not handle Zigbee or other radio protocols.

## Alternatives
None named in the README.

## For you
Skip it unless you have Z-Wave hardware at home, the only case where it becomes an MQTT data source.
