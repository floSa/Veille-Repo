# dalathegreat/Battery-Emulator

> **ESP32 firmware** that reuses electric vehicle batteries for home solar storage.

## The problem
Home batteries are expensive per kilowatt-hour.
Packs from crashed or end-of-life vehicles sit unused.

## What it actually does
Translates the pack's CAN messages into a protocol the solar inverter understands.
Drives contactors and precharge, with safety monitoring.
Separate modules per battery, charger and inverter around a central data model.
Web interface, MQTT, SD card logging and OTA update.

## How it is wired
```mermaid
flowchart TD
  BAT["Pack batterie (CAN)"] --> CAN["Comm_CAN"]
  CAN --> DL["DataLayer"]
  DL --> INV["Inverter Adapters"]
  INV --> RS["Comm_RS485"]
  RS --> OND["Onduleur solaire"]
  DL --> SAF["Safety Monitor"]
  WEB["Webserver"] --> DL
```

## Trying it
```bash
# Aucune commande : utiliser le webinstaller, puis se connecter au
# Wi-Fi « Battery-Emulator » et configurer batterie et onduleur.
```

## Cost and gotchas
A compatible board, battery, inverter and high-voltage cabling to buy.
High voltage is dangerous and regulated; change the default Wi-Fi password.

## What it is not
Not a certified product or a turnkey installation.
Only works with the supported batteries and inverters.

## Alternatives
No alternative named in the README.

## For you
Skip for the job: it is energy and embedded work, interesting only if you have a solar installation to extend.
