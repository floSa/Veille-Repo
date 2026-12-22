# aws/aws-codedeploy-agent

> **AWS CodeDeploy agent** that applies deployments on EC2 instances or on-premises servers.

## The problem
CodeDeploy cannot deploy to a machine without local software executing its instructions.

## What it actually does
Rewrite in Rust: a daemon polls the service, downloads the revision (S3, GitHub, local).
It installs it according to the AppSpec then runs the lifecycle scripts.
The state of deployments is tracked in `runtime/`.

## How it is wired
```mermaid
flowchart TD
  MN["src/main.rs"] --> DA["daemon/"]
  DA --> CP["command_poller"]
  CP --> CC["codedeploy-commands/client.rs"]
  CP --> HC["command_dispatcher.rs"]
  HC --> BD["bundle_downloader"]
  HC --> IN["installer/core.rs"]
  HC --> LE["lifecycle_event/executor.rs"]
```

## Trying it
```bash
git clone https://github.com/aws/aws-codedeploy-agent.git
cd aws-codedeploy-agent
cargo build --release
codedeploy-agent start
codedeploy-agent status
```

## Cost and gotchas
Rust and Cargo to compile. An AWS account and the CodeDeploy service are essential; instances are billed.

## What it is not
Not needed for ECS or Lambda deployments.
Not a standalone deployment tool.

## Alternatives
None named in the README.

## For you
Watch: worth knowing if you ship models to EC2 with CodeDeploy, otherwise useless.
