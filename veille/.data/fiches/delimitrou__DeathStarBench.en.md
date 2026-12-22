# delimitrou/DeathStarBench

> Cloud microservices benchmark **suite**, for researchers and performance engineers.

## The problem
Evaluating infrastructure with toy applications does not reflect real microservice chains.

## What it actually does
Social network, media and hotel reservation are published; e-commerce, banking and drones are still in progress.
Deployment through Helm, OpenShift or Docker; wrk2 injects the load and traces are collected.
Backed by an ASPLOS 2019 paper.

## How it is wired
```mermaid
flowchart TD
  WRK["wrk2/src"] --> SN["socialNetwork"]
  WRK --> HR["hotelReservation"]
  SN --> SRC["services C++"]
  HR --> GO["services Go"]
  SN --> HELM["helm-chart"]
  SN --> MSC["ms_collecter"]
```

## Trying it
No command documented in the root README.

## Cost and gotchas
Free, but running dozens of services requires a cluster or a well-equipped machine. Last push in 2024.

## What it is not
Not a test bench for AI models.
Half of the announced applications are not published.

## Alternatives
Not documented.

## For you
Watch it if you need a realistic load to test observability or autoscaling, otherwise no direct use.
