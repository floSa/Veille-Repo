# netdisco/snmp-info

> **Object-oriented Perl module** for querying network devices over SNMP.

## The problem
Each vendor exposes its SNMP data in different MIBs.

## What it actually does
Picks a subclass from Layer1 to Layer7 according to the device.
Offers common methods: ports, duplex, CDP and LLDP neighbours.
A new device is added with four tables.

## How it is wired
```mermaid
flowchart TD
  I["lib/SNMP/Info.pm"] --> L2["Layer2.pm"]
  I --> L3["Layer3.pm"]
  L2 --> B["Bridge.pm"]
  L3 --> C["CDP.pm"]
  L3 --> LL["LLDP.pm"]
  L3 --> CI["Layer3/Cisco.pm"]
```

## Trying it
No installation command for SNMP::Info. For Net-SNMP, from its source tree:
```bash
./configure --with-perl-modules
```

## Cost and gotchas
Net-SNMP and its `SNMP` Perl module (not the CPAN one), plus the Netdisco MIB bundle.
SNMPv2 transmits the community string in clear text.

## What it is not
Not a monitoring tool: it is the collection layer, created for Netdisco.

## Alternatives
Not documented.

## For you
Skip it unless you do network collection in Perl: a data pipeline would use another collector.
