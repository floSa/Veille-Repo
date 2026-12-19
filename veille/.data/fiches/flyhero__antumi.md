---
schema: 1
depot: flyhero/antumi
source_readme_sha: 1f798f7a72084201
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: surveiller
---

# flyhero/antumi

> Application de bureau qui transforme Claude Code ou Codex en agents nommés, persistants, avec mémoire et permissions.

## Le problème
Un agent en ligne de commande répond puis s'oublie : sans identité fixe ni mémoire, il ne peut pas veiller, recevoir des tâches ou répondre à des collègues.

## Ce que ça fait vraiment
Chaque agent a des consignes, une mémoire, un mode de permission et une session permanente. Il prend des tâches de GitHub, Jira ou Linear, tourne selon un planning, répond sur Feishu, DingTalk ou Slack. Délégation par `@`, équipes, groupes de discussion, bascule de compte à l'épuisement du quota. Données dans `~/.antumi/`.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  A[Sources: GitHub / Jira / Linear] --> B[Antumi backend 127.0.0.1]
  C[Chat: Slack / Feishu] --> B
  B --> D[Agent avec mémoire et permissions]
  D --> E[CLI: Claude Code / Codex]
  E --> F[Worktree + revue]
```

## Essayer
```bash
git clone https://github.com/flyhero/antumi.git
cd antumi
pnpm install
ANTUMI_HOME=~/.antumi-demo pnpm dev
```

## Coût et pièges
Il faut au moins un CLI d'agent installé et connecté. Node 22.14+ et pnpm 12 pour la source. Le mode « tout autoriser » s'applique aux runs sans surveillance. L'ordinateur doit rester éveillé. Documentation d'abord en chinois.

## Ce que ce n'est pas
Pas un nouvel agent : il pilote tes CLI existants. Le README prévient que passer par un proxy un compte d'abonnement peut enfreindre les conditions d'utilisation. AGPL-3.0, sauf le SDK de plugins en MIT.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : la coordination de plusieurs agents avec permissions et mémoire est instructive ; la licence AGPL et un seul mainteneur demandent de la prudence.

