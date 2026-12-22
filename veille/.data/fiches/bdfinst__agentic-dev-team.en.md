# bdfinst/agentic-dev-team

> **Three Claude Code plugins: agent team, security audit and plugin tooling.**

## The problem
A coding assistant on its own skips the specification, the tests and the review.

## What it actually does
`dev-team` chains `/specs`, `/plan`, `/build`, `/pr` with human validation between steps.
A hook blocks every commit until `/code-review` has passed on the staged files.
`security-assessment` runs the SAST tools then agents that filter out false positives.
`marketplace-dev` generates and audits plugins.

## How it is wired
```mermaid
flowchart TD
  MP[".claude-plugin/marketplace.json"] --> DT["plugins/dev-team"]
  MP --> SA["plugins/security-assessment"]
  MP --> MD["plugins/marketplace-dev"]
  DT --> SA
  EV["evals/"] --> SC["scripts/"]
  TS["tests/"] --> DT
```

## Trying it
```bash
claude plugin marketplace add bdfinst/agentic-dev-team
claude plugin install dev-team@bfinster
```

## Cost and gotchas
Claude Code required, with `jq` and `gh`; multi-agent review consumes tokens at your expense.
The security part requires Python 3.10 and several SAST tools.

## What it is not
The commit block is not insurmountable: `git commit --no-verify` bypasses it.
Security detection relies on third-party tools; the agents only judge.

## Alternatives
No alternative repository named in the README.

## For you
Watch: the review gate before commit and the agent evals are worth studying for your own plugins.
