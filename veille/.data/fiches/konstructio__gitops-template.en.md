# konstructio/gitops-template

> **Kubefirst GitOps template**: Terraform and ArgoCD registry per cloud and git host.

## The problem
Setting up a Kubernetes platform with consistent CD, secrets and IaC takes time.

## What it actually does
One directory tree per cloud and git pair (aws-github, civo-gitlab, k3d-github…).
Terraform is run by Atlantis on pull requests.
Argo CD applies the registry, with the metaphor example application in development, staging and production.

## How it is wired
```mermaid
flowchart TD
  ROOT["Makefile"] --> AWSGH["aws-github"]
  ROOT --> K3D["k3d-github"]
  AWSGH --> TF["terraform"]
  AWSGH --> REG["registry argocd"]
  ATL["atlantis.yaml"] --> TF
  REG --> META["metaphor"]
  META --> CHARTS["metaphor/charts"]
```

## Trying it
No documented command: the repository is consumed by the kubefirst CLI.

## Cost and gotchas
The template is free (MIT), cloud resources are billed. Any change to a `.tf`, even a space, triggers Atlantis.

## What it is not
It is not the kubefirst CLI.
It is not usable as is without its variables replaced.

## Alternatives
No alternative named in the README.

## For you
Keep an eye on it: a good model of Argo CD, Atlantis and Vault organisation for an MLOps platform.
