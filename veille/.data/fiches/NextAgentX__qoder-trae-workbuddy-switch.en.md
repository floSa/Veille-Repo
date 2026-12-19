# NextAgentX/qoder-trae-workbuddy-switch

> Local multi-account manager for WorkBuddy, CodeBuddy, TraeWork and Qoder, with an OpenAI-compatible quota gateway.

## The problem
Juggling several accounts across these AI IDEs forces you to log out and back in by hand.

## What it actually does
One-click account switching with a prior backup, across six scopes (3 products, China and international versions). Automatic check-in, token and credit statistics, session synchronization. Exposes quotas through a local OpenAI and Anthropic gateway.

## How it is wired
Mermaid based on the provided diagram, simplified.

```mermaid
flowchart LR
    S["Produits WorkBuddy Trae Qoder"] --> A["Base de comptes"]
    A --> U["Usage"]
    A --> X["Sessions"]
    U --> G["Passerelle compatible OpenAI"]
    G --> O["Cursor Claude Code OpenWebUI"]
```

## Trying it
```bash
npm install
npm run build
cargo build --release -p buddy-switch-server
./target/release/buddy-switch
```

## Cost and gotchas
PolyForm Noncommercial license: no commercial use. Writes into the clients' authentication files. Sharing quotas through a gateway may violate the services' terms.

## What it is not
Not official, and not maintained under any commitment. Docker version: a server without client switching.

## Alternatives
No named alternative; two projects are cited as inspirations (workbuddy-switch, workbuddy2api).

## For you
Ignore: an account-tinkering tool, forbidden for professional use, and nothing useful for a data or MLOps pipeline.
