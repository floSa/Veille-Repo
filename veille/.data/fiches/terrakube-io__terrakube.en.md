# terrakube-io/terrakube

> Open source platform to run Terraform and OpenTofu as a team, with a private registry and policies.

## The problem
Without a shared platform, Terraform state, runs, permissions and compliance checks stay scattered from one workstation to the next.

## What it actually does
Organizations and workspaces, a private registry of modules and providers, GitHub, GitLab, Bitbucket and Azure DevOps integrations. Runs go through an internal executor, agents or ephemeral Kubernetes jobs. OPA policies, drift detection, dynamic AWS, Azure, GCP and Vault credentials, authentication via Dex. Compatible with the CLI's `cloud` block.

## How it is wired
```mermaid
flowchart TB
  A[Navigateur / CLI] --> B[UI + API]
  B -->|exécute| C[Executor]
  B --> D[(Base SQL)]
  C --> E[(Redis)]
  C --> F[(Stockage objet)]
  B --> G[Dex + fournisseur d'identité]
```

## Trying it
```bash
terraform login terrakube-api.example.com
terraform plan
```
Opening a GitHub Codespace lets you test without any installation. Installation via Helm or Docker Compose, detailed in the documentation.

## Cost and gotchas
You need to deploy the API, executor, PostgreSQL or Azure SQL, Redis, object storage (S3, Azure Blob, GCS) and Dex. Real operational load. 121 open issues.

## What it is not
Not a simple local Terraform tool. It does not manage your infrastructure code for you: it runs it.

## Alternatives
No alternative named in the README.

## For you
Watch: relevant if you industrialize ML platform infrastructure with Terraform; too heavy for individual use.
