# wez/govee2mqtt

> **Bridge between Govee devices and Home Assistant** via MQTT, for home automation.

## The problem
Govee lights and sensors do not integrate well with Home Assistant, and often go through the cloud.

## What it actually does
Queries devices through the local network, the official API, AWS IoT and an undocumented API, merges the states and publishes MQTT entities: lights, sensors, scenes, colour segments.

## How it is wired
```mermaid
flowchart TD
  L["src/lan_api.rs"] --> D["service/device.rs"]
  P["src/platform_api.rs"] --> D
  I["service/iot.rs"] --> D
  D --> S["service/state.rs"]
  C["coordinator.rs"] --> H["hass.rs"]
  H --> LI["hass_mqtt/light.rs"]
```

## Trying it
No command in the README: it points to the guides for the Home Assistant add-on, Docker and configuration.

## Cost and gotchas
You need Home Assistant with an MQTT broker, and Govee devices. Scenes require an API key; IoT mode requires your Govee credentials. 355 open issues.

## What it is not
Not guaranteed support for the whole Govee catalogue: local control depends on the model. The IoT interface used is neither documented nor likely supported.

## Alternatives
- govee-lan-hass: earlier work by the same author, limited to the local network.
- homebridge-govee: the origin of the AWS IoT support, for HomeKit.

## For you
Skip: personal home automation, with no data or AI value unless you own these devices.
