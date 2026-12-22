# moabukar/tech-vault

> **Collection of DevOps interview questions and exercises**, for candidates and technical recruiters.

## The problem
Revising Linux, networking, cloud and Kubernetes before an interview without a common thread takes a long time.

## What it actually does
Questions with answers by theme, quizzes and hands-on Docker, Terraform, Ansible and Helm challenges.
Scripts draw a question at random.

## How it is wired
```mermaid
flowchart TD
  RD["README.md"] --> QZ["quiz/networking.md"]
  RD --> DS["dsa-challenges"]
  RD --> DC["devops-challenges/code"]
  GO["misc/go/random.go"] --> RD
  PY["misc/py/randomiser.py"] --> RD
```

## Trying it
No readable install command in the excerpt; read directly.

## Cost and gotchas
Free. The answers need cross-checking: for example `netstat` and `telnet` are dated tools.

## What it is not
Neither a progressive course nor a certification; nothing specific to MLOps in the excerpt.

## Alternatives
None named in the README.

## For you
Useful for revising the infrastructure part of an MLOps interview; insufficient for the models and data part.
