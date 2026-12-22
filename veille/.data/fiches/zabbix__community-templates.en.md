# zabbix/community-templates

> **Community catalog** of Zabbix monitoring templates, for system and network administrators.

## The problem
Hand-writing the metrics and alerts for each device or application takes a lot of time.

## What it actually does
Groups templates by category then by vendor: network, servers, storage, systems, databases, virtualization, UPS, printers. You download a template, import it into the targeted Zabbix version and configure the host. It also covers cases such as Kafka, Kubernetes, Docker or NVIDIA and Intel GPU sensors.

## How it is wired
```mermaid
flowchart TD
  A["Network_Devices"] --> E["README.md index"]
  B["Server_Hardware"] --> E
  C["Databases"] --> E
  D["Virtualization"] --> E
  F["Power_(UPS)"] --> E
  E --> G["Import dans Zabbix"]
```

## Trying it
No command documented: download the template file, import it into Zabbix, follow its prerequisites then link it to a host.

## Cost and gotchas
You need a Zabbix server. Quality, targeted version and documentation vary from one template to another, with duplicates and names in several languages: test before production.

## What it is not
Not the official templates shipped with Zabbix, nor a standalone monitoring tool. No maintenance guarantee per template.

## Alternatives
None cited in the README.

## For you
Worth watching: useful if your infrastructure or compute servers are monitored by Zabbix, otherwise of no interest since the templates only serve it.
