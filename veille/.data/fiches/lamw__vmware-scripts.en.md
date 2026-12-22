# lamw/vmware-scripts

> **Collection** of sample scripts for administering VMware environments.

## The problem
Automating VMware deployment and auditing often means starting from scratch.

## What it actually does
Scripts sorted by language: Perl and shell for legacy, PowerShell, Python and Terraform for VCF and vSAN.
Sample JSON and YAML files and API calls come with them.

## How it is wired
```mermaid
flowchart TD
  PS["powershell/"] --> JS["json/"]
  PS --> REST["rest/"]
  PY["python/"] --> REST
  TF["terraform/"] --> YA["yaml/"]
  PE["perl/"] --> JS
  SH["shell/"] --> JS
```

## Trying it
No documented command.

## Cost and gotchas
The scripts are free, but a licensed VMware infrastructure is required. These are examples: review them before running.

## What it is not
Not a single tool nor a supported product.

## Alternatives
Not documented.

## For you
Skip it unless your MLOps runs on VMware; then it serves as a reserve of examples.
