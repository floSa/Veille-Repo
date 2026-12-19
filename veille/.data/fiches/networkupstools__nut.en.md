# networkupstools/nut

> A set of programs to monitor and control UPS units and PDUs, with clean machine shutdown.

## The problem
When the power goes out, servers must shut down cleanly before the UPS battery runs out.

## What it actually does
Drivers talk to the devices and bring them back to a common interface. The `upsd` server caches this data and answers clients. `upsmon` shuts the system down before the battery is empty, `upsc` queries variables, and CGIs display the status on the web. Several machines can depend on a single UPS (primary and secondary mode).

## How it is wired
```mermaid
flowchart TD
  UPS["UPS PDU SCD Devices"] --> DRV["Drivers drivers/main.c"]
  DRV --> UPSD["upsd server/upsd.c"]
  UPSD --> LIB["upsclient.c"]
  LIB --> MON["upsmon.c"]
  LIB --> CMD["upscmd.c"]
  CONF["ups.conf upsconf.c"] --> UPSD
```

## Trying it
```bash
/usr/local/ups/sbin/upsdrvctl start
/usr/local/ups/bin/upsc sparky@localhost
```

## Cost and gotchas
Free. A compatible UPS (hardware compatibility list) and configuration in `ups.conf` are required. Warning: `upsdrvctl shutdown` cuts power to the UPS and can corrupt mounted filesystems. The README text provided is truncated.

## What it is not
Not a software monitoring tool: it manages electrical hardware. Fixes are not backported to older versions. The license is present but not identified by GitHub.

## Alternatives
Apcupsd: the README mentions an `apcupsd-ups` gateway driver to that daemon for APC UPS units.

## For you
Ignore: useful for a homelab or a GPU server rack on a UPS, unrelated to the data/AI watch.
