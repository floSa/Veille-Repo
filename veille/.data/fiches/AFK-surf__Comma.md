---
schema: 1
depot: AFK-surf/Comma
source_readme_sha: 52b1f9c7100d7f3a
ecrite_le: 2026-12-19
nature: service
deploiement: docker
prerequis: [Docker, clé d'API, beaucoup de RAM]
cout: clé d'API à ta charge
maturite: expérimental
gouvernance: entreprise
alertes: [licence copyleft]
verdict: surveiller
---

# AFK-surf/Comma

> Agent personnel open source qui transforme tes demandes en tâches persistantes, exécutées en boucle jusqu'au bout.

## Le problème
Les agents liés à une conversation perdent contexte et travail d'un appareil à l'autre, et s'arrêtent quand tu fermes la session.

## Ce que ça fait vraiment
Convertit les demandes en tâches suivies sur un tableau (en cours, à valider, terminé). Chaque tâche tourne dans sa boucle d'agent. Des « Loops » surveillent boîte mail, dépôt ou flux. Peut piloter Codex, Claude Code, Pi ou Kimi sur ton Mac. Runtime Elixir, propriétés vérifiées en Lean et TLA+.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.

```mermaid
flowchart LR
    U["Chat et appareils"] --> T["Tâches"]
    T --> A["Agents Elixir"]
    A --> M["Modèle via ta clé"]
    A --> S["Salix sur ton Mac"]
    A --> D[("PostgreSQL Redis MinIO ClickHouse")]
```

## Essayer
```sh
cp .env.example .env
docker compose up -d --build
pnpm install
make dev
```

## Coût et pièges
Pile lourde : PostgreSQL, Redis, MinIO, ClickHouse, Mailpit, premier build long. Appels modèle facturés par ton fournisseur. Accès public : reverse proxy HTTPS et vrai SMTP ; certaines fonctions (réunions, VM d'agents) exigent des runtimes absents du dépôt.

## Ce que ce n'est pas
Pas un simple script d'agent : c'est une plateforme complète. La vérification formelle ne prouve pas la qualité des réponses du modèle, seulement que le runtime suit ses règles.

## Alternatives
Aucune alternative nommée ; Codex et Claude Code sont des agents qu'il orchestre.

## Pour toi
À surveiller : l'approche tâches persistantes et vérification formelle est intéressante pour du MLOps d'agents, mais la pile est lourde et le dépôt a deux mois.

