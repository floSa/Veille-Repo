# aquasecurity/tracee

> Runtime security and observability tool for Linux, based on eBPF, for platform and security teams.

## The problem
Without visibility into what processes and containers do at the kernel level, suspicious activity goes unnoticed.

## What it actually does
eBPF probes capture system events, processed in user space, then evaluated by a signature and rule engine. Results are output via CLI, gRPC or HTTP. Container and Kubernetes integrations (Helm), Prometheus metrics and Grafana dashboards exist.

## How it is wired
```mermaid
flowchart TD
  K["Kernel eBPF Probes pkg/ebpf"] --> L["Loader pkg/cmd/initialize"]
  L --> EV["pkg/events et events_pipeline"]
  EV --> SIG["pkg/signatures et tracee-rules"]
  EV --> API["pkg/server grpc http"]
  SIG --> API
  API --> OBS["pkg/metrics"]
```

## Trying it
```bash
docker run --name tracee -it --rm \
  --pid=host --cgroupns=host --privileged \
  -v /etc/os-release:/etc/os-release-host:ro \
  -v /var/run:/var/run:ro \
  aquasec/tracee:latest
helm repo add aqua https://aquasecurity.github.io/helm-charts/
helm install tracee aqua/tracee --namespace tracee --create-namespace
```

## Cost and gotchas
Free. The container runs in privileged mode with the host namespaces, which requires elevated rights; Linux with an eBPF-compatible kernel (prerequisites page). Mac users must read the dedicated FAQ.

## What it is not
A defensive detection tool, not prevention: it observes and alerts. Not for Windows.

## Alternatives
No alternative named in the README.

## For you
Worth watching: useful if you operate Kubernetes clusters serving models and want runtime detection; otherwise it is security scope.
