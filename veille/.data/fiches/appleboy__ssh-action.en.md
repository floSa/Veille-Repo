# appleboy/ssh-action

> **GitHub Action** that runs commands on a remote server over SSH.

## The problem
Deploying from CI to your own machine forces you to manage keys, connection and script by hand.

## What it actually does
Runs a script or a file on one or more hosts, with key or password, variable passing, proxy jump, fingerprint verification and output capture. Built on Go and drone-ssh.

## How it is wired
```mermaid
flowchart TD
  W["Workflow GitHub Actions"] --> A["action.yml"]
  A --> B["entrypoint.sh"]
  G[".goreleaser.yaml"] --> B
  B --> P["Proxy facultatif"]
  P --> H["Hôte SSH"]
```

## Trying it
```yaml
uses: appleboy/ssh-action@v1
with:
  host: ${{ secrets.HOST }}
  username: ${{ secrets.USERNAME }}
  key: ${{ secrets.KEY }}
  script: whoami
```

## Cost and gotchas
Free action, GitHub minutes according to your plan, server to be supplied. Set `fingerprint` to guard against interception. Without `set -e`, an error does not stop the script. Without `version`, the latest drone-ssh version is used.

## What it is not
It is not a deployment tool with rollback, nor a configuration management tool.

## Alternatives
None named as a replacement.

## For you
Handy for deploying a model or a service on a rented GPU server; pin the version and the host key.
