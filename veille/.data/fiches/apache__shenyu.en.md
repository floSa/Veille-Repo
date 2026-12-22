# apache/shenyu

> **A plugin-based Java API gateway, for teams operating microservices and AI services.**

## The problem
Routing, securing and rate limiting heterogeneous services inside each application duplicates work.
Model calls escape cost control.

## What it actually does
Processes each request through a chain of plugins: HTTP, Dubbo, gRPC, WebSocket routing, authentication, rate limiting.
An Admin console distributes configuration to the replicas.
AI side: model proxy, token limit, sensitive word filtering, MCP server.

## How it is wired
```mermaid
flowchart TD
  CLI["shenyu-client"] --> REG["shenyu-register-center"]
  REG --> ADM["shenyu-admin"]
  ADM --> SYNC["shenyu-sync-data-center"]
  SYNC --> WEB["shenyu-web"]
  WEB --> PLG["shenyu-plugin"]
  K8S["shenyu-kubernetes-controller"] --> ADM
```

## Trying it
```bash
docker network create shenyu
docker run -d --name shenyu-demo --network shenyu nginx:stable-alpine
curl -fsS http://localhost:9095/actuator/health
curl -i http://localhost:9195/index.html
```

## Cost and gotchas
In-memory H2 database by default: configure a persistent one in production.
Secrets to generate (JWT, WebSocket token, local key).

## What it is not
Not a managed service nor a lightweight gateway.
Several features have moved out of the core to the plugin repository or are deprecated (Apollo, Hystrix).

## Alternatives
None cited in the README.

## For you
Keep an eye on it for centralising LLM calls with quotas if your team knows Java; otherwise operating it weighs heavily.
