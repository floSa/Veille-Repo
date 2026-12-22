---
schema: 1
depot: xlang-ai/Spider2
source_readme_sha: fb431e69c4988ed6
ecrite_le: 2026-12-22
nature: dataset
deploiement: autre
prerequis: [clé d'API, service tiers, compte à créer, Docker]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: communauté
alertes: [dépend d'un SaaS]
verdict: surveiller
---

# xlang-ai/Spider2

> **Banc d'essai text-to-SQL** sur des flux d'entreprise réels, pour évaluer des modèles et agents.

## Le problème
Les bancs text-to-SQL classiques utilisent de petites bases propres.
Ils surestiment ce qu'un modèle sait faire sur un entrepôt réel.

## Ce que ça fait vraiment
Trois jeux : Snow sur Snowflake, Lite sur BigQuery, Snowflake et SQLite (547 exemples chacun), DBT sur DuckDB (68 tâches).
Des agents de référence résolvent les tâches, puis des suites d'évaluation comparent aux résultats attendus.
Seule une partie des réponses de référence est publique ; le score complet passe par le classement.

## Comment c'est branché
```mermaid
flowchart TD
  AGL["spider-agent-lite"] --> LITE["spider2-lite"]
  AGS["spider-agent-snow"] --> SNOW["spider2-snow"]
  AGD["spider-agent-dbt"] --> DBT["spider2-dbt"]
  LITE --> ELITE["spider2-lite/evaluation_suite"]
  SNOW --> ESNOW["spider2-snow/evaluation_suite"]
  GOLD["gold-tables"] --> ELITE
```

## Essayer
Aucune commande dans le README : créer les comptes BigQuery et Snowflake, puis suivre les dossiers des agents.

## Coût et pièges
Snow et DBT sont annoncés sans coût ; Lite engendre des frais BigQuery. L'accès Snowflake se demande par formulaire.
Le modèle évalué reste à ta charge. Ne pas affiner un modèle sur les SQL de référence.

## Ce que ce n'est pas
Ce n'est pas un moteur text-to-SQL à mettre en service.
Ce n'est pas exécutable hors ligne dans sa version complète.

## Alternatives
Aucune proposée en remplacement dans le README.

## Pour toi
À surveiller si tu évalues des agents SQL, car il teste des bases et dialectes proches de la réalité d'entreprise.

