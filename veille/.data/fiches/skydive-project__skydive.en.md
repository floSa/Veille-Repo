# skydive-project/skydive

> Real-time network topology and flow analyzer, for operators of virtualized and Kubernetes infrastructures.

## The problem
Understanding what happens in a network of VMs and containers means stitching topology, flows and history together by hand.

## What it actually does
Agents collect topology and flows and send them to a central analyzer; everything is stored in Elasticsearch. Queries use the Gremlin language, plus a REST API, a web interface and a command line. Connectors for OpenStack, Docker, OpenContrail and Kubernetes, with no dependence on a particular SDN. You can follow a flow along a path, with full history.

## How it is wired
Simplified diagram based on the card, no diagram provided.
```mermaid
flowchart TD
  A[Agents Skydive] --> B[Analyzer]
  B --> C[Elasticsearch]
  B --> D[Interface web 8082]
  B --> E[API REST Gremlin]
  A --> F[Connecteurs Docker K8s OpenStack]
```

## Trying it
```console
curl -Lo - https://github.com/skydive-project/skydive-binaries/raw/jenkins-builds/skydive-latest.gz | gzip -d > skydive && chmod +x skydive && sudo mv skydive /usr/local/bin/
SKYDIVE_ETCD_DATA_DIR=/tmp SKYDIVE_ANALYZER_LISTEN=0.0.0.0:8082 sudo -E /usr/local/bin/skydive allinone
```

## Cost and gotchas
Free. All-in-one mode is launched with sudo; full history requires Elasticsearch (via Docker Compose). The last push dates from September 2025, more than a year ago, with 133 open issues.

## What it is not
Not a model monitoring or scheduling tool. No sign of recent activity as of the catalogue date.

## Alternatives
No alternative cited in the README.

## For you
Ignore: network observability for infrastructure, neglected for over a year; for MLOps on Kubernetes, an actively maintained tool will be safer.
