# ColeMurray/background-agents

> Self-hosted system of background coding agents, for a team within a single organization.

## The problem
A local agent monopolizes the machine and cannot be shared between colleagues.

## What it actually does
Runs each session in a sandbox with Node, Python, git and a browser.
Is driven through web, Slack, GitHub, Linear, webhooks or scheduled tasks, and opens PRs.
Control plane on Cloudflare, sandboxes on Modal, Daytona, E2B or others.
Allows multi-repository sessions, multi-user collaboration and parallel sub-agents.

## How it is wired
```mermaid
flowchart TD
  WEB["packages/web"] --> CP["control-plane"]
  CP --> SB["sandbox-runtime"]
  CP --> D1["terraform/d1"]
  CP --> SH["shared"]
  TF["terraform/environments"] --> CP
```

## Trying it
No installation command in the README, which points to `docs/SETUP_GUIDE.md`.

## Cost and gotchas
Bills from Cloudflare, the sandbox provider and the model (key or subscription).
Git credentials are cached on disk and snapshots may retain them.

## What it is not
Not multi-tenant: all users must be trusted.
Per-team isolation is in `shadow` mode by default, therefore not enforced.

## Alternatives
Ramp Inspect is the cited inspiration, but it is not a repository you can install.

## For you
Follow closely for equipping a team with agents, after a serious security review.
