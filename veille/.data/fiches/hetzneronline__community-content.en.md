# hetzneronline/community-content

> Hetzner's **community tutorials** on server administration, in several languages.

## The problem
Installing a VPN, a cluster or a service on a rented server requires reliable step-by-step guides.

## What it actually does
Gathers Markdown tutorials by topic, with English or German versions, some accompanied by scripts or Terraform files.
Contributions go through pull requests and review.

## How it is wired
```mermaid
flowchart TD
  CT["contributing.md"] --> TPL["tutorial-template.md"]
  TPL --> TUT["tutorials/"]
  LINT[".markdownlint.jsonc"] --> TUT
  TUT --> K8S["install-kubernetes-cluster"]
  TUT --> AI["ai-chatbot-with-ollama-and-open-webui"]
  K8S --> TF["howto-hcloud-terraform"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free to read; the examples often assume a paid server at Hetzner. Slow reviews for lack of maintainers.

## What it is not
Not official product documentation guaranteed to be up to date.
Quality varies by author.

## Alternatives
- None cited in the README.

## For you
Watch: useful as a stock of recipes to self-host a model or a cluster at low cost.
