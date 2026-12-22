# StuckAtPrototype/AirCube

> **Open air quality sensor for Home Assistant, over Zigbee, Bluetooth or USB.**

## The problem
Knowing when to air a room requires measurements, and consumer sensors often depend on a cloud.

## What it actually does
Measures temperature, humidity, eCO2, eTVOC and a VOC index; the Pro version adds true CO2 and light. An LED indicates the status. Firmware, circuit board, enclosure, web and Windows applications are open.

## How it is wired
```mermaid
flowchart TD
  MC["firmware/main/main.c"] --> DR["ens16x_driver.c / scd41.c"]
  DR --> EV["environmental.c"]
  EV --> LD["led.c"]
  EV --> ZB["zigbee.c"]
  EV --> BL["ble_bthome.c"]
  ZB --> ZH["zha/aircube.py"]
  SP["serial_protocol.c"] --> WS["web/js/serial.js"]
```

## Trying it
```bash
git clone https://github.com/StuckAtPrototype/AirCube.git
cd AirCube/scripts
pip install -r requirements.txt
python aircube_app.py
```

## Cost and gotchas
Hardware to buy or assemble; a Zigbee dongle of about $13 for Zigbee. 3-minute warm-up, about 1 hour on first boot.

## What it is not
The eCO2 of the base version is an estimate derived from VOCs, not a CO2 measurement. AQI-S is obsolete and equals 0.

## Alternatives
None cited in the README.

## For you
Watch if you want a home-grown source of time series (CSV, Home Assistant) for a personal data project.
