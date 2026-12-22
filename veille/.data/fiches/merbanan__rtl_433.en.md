# merbanan/rtl_433

> **Software-defined radio receiver that decodes wireless sensors on the ISM bands into structured data.**

## The problem
Weather stations, TPMS or meters transmit proprietary radio protocols that are unreadable without a decoder.

## What it actually does
Reads samples from an SDR receiver or a file.
Detects and slices the pulses, then applies a catalogue of protocol decoders.
Outputs events as JSON, CSV, MQTT, InfluxDB, syslog or HTTP.

## How it is wired
```mermaid
flowchart TD
  sdr["sdr.c"] --> main["rtl_433.c"]
  main --> base["baseband.c"]
  base --> detect["pulse_detect.c"]
  detect --> slicer["pulse_slicer.c"]
  slicer --> reg["r_api.c"]
  reg --> data["data.c"]
  data --> mqtt["output_mqtt.c"]
```

## Trying it
```bash
sudo apt install rtl-433
brew install rtl_433
rtl_433 -h
```

## Cost and gotchas
Free software under GPL-2.0, but you need a receiver compatible with RTL-SDR or SoapySDR.
Some protocols require tuning the frequency and sample rate.

## What it is not
Not limited to 433 MHz despite its name, and not a transmitter: it is a receiver.

## Alternatives
No alternative named in the README.

## For you
A good source of real data for an IoT or time series project, via MQTT or InfluxDB, if you have a dongle.
