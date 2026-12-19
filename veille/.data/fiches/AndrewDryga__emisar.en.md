# AndrewDryga/emisar

> CLI or MCP gateway that gives AI agents bounded actions on Linux servers.

## The problem
Giving an agent a production shell is dangerous. Without a safeguard, you cannot say what it may run or trace what it did.

## What it actually does
A small runner installed on the host connects outbound to the emisar control plane. The agent can only request actions declared in "packs" (executable, typed arguments, risk, limits). A policy decides: automatic execution, approval or refusal. Output is redacted and every attempt is logged.

## How it is wired
```mermaid
flowchart TD
    A["Client IA : CLI ou MCP"] --> B["Plan de contrôle emisar : portal"]
    B --> C["Politique et approbation"]
    C --> D["Runner Go sortant"]
    D --> E["Vérification du hash du pack"]
    E --> F["Commande déclarée sur l'hôte"]
    D --> G["Journal JSONL chaîné"]
```

## Trying it
```bash
curl -fsSL https://emisar.dev/install.sh \
  | sudo EMISAR_ENROLLMENT_KEY=emkey-enroll-... bash
./run bootstrap
coop build
coop run -- ./run setup
```

## Cost and gotchas
You need an emisar account (the enrollment key comes from the console) and a Linux host with systemd and sudo. The runner executes actions with the rights of its system user, without isolation.

## What it is not
Not a sandbox: permitted destructive actions have real effects. The `shell` pack (staging only) is an exception that must not be installed in production. The control plane is a hosted service.

## Alternatives
No alternative named in the README.

## For you
Worth watching: the idea of bounding an agent with typed actions and audit is solid for MLOps, but the repository is seven months old, has a single author and an unidentified license.
