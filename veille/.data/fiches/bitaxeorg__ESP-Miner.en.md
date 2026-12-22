# bitaxeorg/ESP-Miner

> **ESP32 firmware** for Bitaxe Bitcoin miners, with the AxeOS administration interface.

## The problem
An ASIC miner needs software to talk to the pool, drive the chips and monitor heat.

## What it actually does
Receives work via Stratum V1 or V2, distributes it to the ASIC chips and returns shares.
Monitors power supply and temperature.
Embedded web interface and REST and WebSocket API, mDNS discovery.

## How it is wired
```mermaid
flowchart TD
  ST["stratum_task.c"] --> CJ["create_jobs_task.c"]
  CJ --> MJ["components/mining_job"]
  MJ --> AS["components/asic"]
  AS --> AR["asic_result_task.c"]
  AR --> ST
  HS["http_server.c"] --> AX["axe-os"]
```

## Trying it
```bash
pip install --upgrade bitaxetool
bitaxetool --config ./configs/config-401.csv
curl http://YOUR-BITAXE-IP/api/system/info
```

## Cost and gotchas
You need a Bitaxe and must pay for electricity. Overclocking without cooling can damage the device. Some routers block mining.

## What it is not
Not PC mining software.
Nothing guarantees a gain: the README gives no profitability figures.

## Alternatives
Not documented in the README.

## For you
Skip: hardware mining brings nothing to data or AI work.
