# PaloAltoNetworks/cortex-cloud-devsecops-workshop

> **DevSecOps workshop** around Cortex Cloud: security analysis of code, container and Terraform.

## The problem
Teams discover flaws after deployment for lack of checks in the pipeline.

## What it actually does
A small `hello.py` program is containerised with a Dockerfile then deployed with Terraform (`deployment_gce.tf`, `vertex.tf`).
The `DevSecOps-lab.md` guide walks through the scanning exercises on these three layers.

## How it is wired
```mermaid
flowchart TD
A1["README.md"] --> A2["guide/DevSecOps-lab.md"]
A2 --> B3["code/Dockerfile"]
A2 --> C1["code/deployment_gce.tf"]
B1["code/hello.py"] --> B3
B3 --> C1
C1 --> C2["code/vertex.tf"]
```

## Trying it
No documented commands in the README.

## Cost and gotchas
Access to Cortex Cloud (a commercial product) and to a Google Cloud project likely, billed at your expense.
No licence, last push in September 2025.

## What it is not
Not a reusable tool: workshop material.
The README is two lines long.

## Alternatives
None named in the README.

## For you
Skip, unless you are a Cortex Cloud customer, since the exercise is tied to a commercial product and poorly documented.
