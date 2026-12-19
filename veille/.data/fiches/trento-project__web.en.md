# trento-project/web

> SUSE web interface that checks the configuration of SAP HANA clusters, for SAP administrators.

## The problem
Configuration errors in high-availability SAP systems (Pacemaker, Corosync, SBD) are only noticed when a failure occurs.

## What it actually does
Trento Web is the control plane: it receives discoveries from agents installed on each host, and Wanda runs the compliance checks against SUSE best practices. The interface shows hosts, clusters, SAP systems, HANA databases, and a catalog of checks. Basic Prometheus integration, alerts, OpenAPI API.

## How it is wired
```mermaid
flowchart TD
  cfg["config/config.exs"] --> core["lib/trento"]
  web["lib/trento_web"] --> core
  core --> repo["priv/repo"]
  fix["container_fixtures"] --> dock["docker-compose.yaml"]
  dock --> web
  e2e["test/e2e"] --> web
```

## Trying it
No command in the README: it points to the SUSE installation guide, the Ansible repository (trento-project/ansible), the Helm charts (trento-project/helm-charts) and the "hack on the Trento Web" guide for development.

## Cost and gotchas
Free, GPL-3.0. An Elixir/Phoenix application that relies on PostgreSQL, RabbitMQ, Keycloak, Prometheus, plus agents and Wanda to deploy.

## What it is not
Not a standalone tool: without agents or Wanda, it sees nothing. It only serves SAP on SUSE.

## Alternatives
No alternative named in the README.

## For you
Ignore: an SAP/SUSE operations tool, unrelated to data / AI / MLOps work.
