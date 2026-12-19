# GitHubSecurityLab/gh-secure

> GitHub CLI extension that enables a repository's security protections in two minutes.

## The problem
Branch protection, secret scanning, Dependabot and CodeQL are rarely all enabled on an open source repository.

## What it actually does
Enables or checks five features: branch protection, private vulnerability reporting, secret scanning with push protection, Dependabot and CodeQL. Interactive mode, `--yes` or `--dry-run`. The `provenance` command checks workflows' build attestations and can ask Copilot for a fix.

## How it is wired
```mermaid
flowchart TD
  A["cmd/gh-secure/main.go"] --> B["internal/cmd/root.go"]
  B --> C["internal/cmd/enable.go"]
  B --> D["internal/cmd/status.go"]
  C --> E["internal/security/orchestration.go"]
  E --> F["internal/github/client.go"]
  B --> G["internal/provenance/scan.go"]
```

## Trying it
```bash
gh extension install GitHubSecurityLab/gh-secure
gh secure status
gh secure --yes --dry-run
```

## Cost and gotchas
Free for open source, with an authenticated `gh` and admin or maintain rights on the repository. `provenance assist` consumes your Copilot quota and sends the workflow to Copilot. Private repositories: GitHub Secret Protection or Code Security licenses may apply.

## What it is not
Not a security guarantee: it enables safeguards, it does not fix code. The extension shipped in 1.x is still the Bash script; the Go version is in development.

## Alternatives
No alternative named in the README.

## For you
Adopt: security hygiene for your ML repositories in one command, without changing code, with `--dry-run` to see before applying.
