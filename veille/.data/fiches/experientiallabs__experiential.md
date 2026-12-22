---
schema: 1
depot: experientiallabs/experiential
source_readme_sha: 5388a0c608a0c0bf
ecrite_le: 2026-12-22
nature: service
deploiement: pip
prerequis: [clé d'API]
cout: clé d'API à ta charge
maturite: expérimental
gouvernance: entreprise
alertes: [télémétrie]
verdict: surveiller
---

# experientiallabs/experiential

> **Passerelle et routeur de LLM** compatible OpenAI pour piloter budgets et modèles d'agents.

## Le problème
Des agents qui appellent plusieurs fournisseurs échappent au contrôle des coûts, des droits et de la qualité.

## Ce que ça fait vraiment
Démarre une passerelle locale servant des modèles hébergés, sur ta clé ou locaux, par une API unique.
Délivre des clés avec alias et budget, et contrôle qui utilise quel modèle.
À partir de traces OpenTelemetry, construit une simulation, évalue et ajuste un routeur.
Peut aussi affiner un modèle ouvert avec Tinker.

## Comment c'est branché
```mermaid
flowchart TD
  CLI["exp/cli/app.py"] --> GW["native/src/server.rs"]
  GW --> RT["gateway/routing.py"]
  RT --> PV["providers/transport.py"]
  TR["traces/ingest"] --> ST["project/store.py"]
  ST --> WM["world_model/application.py"]
  EV["evaluation/service.py"] --> FIT["router/fit/workflow.py"]
  FIT --> RT
```

## Essayer
```bash
pip install experiential
exp
exp build support-agent
exp optimize model support-agent
exp config telemetry disable
```

## Coût et pièges
Clés de fournisseurs et budget d'inférence à ta charge. Télémétrie PostHog activée par défaut. La version hébergée demande de téléverser tes traces.

## Ce que ce n'est pas
Pas un modèle : c'est une couche entre tes agents et les fournisseurs.
Projet créé en juin 2026, encore jeune.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller, car routage et budget par agent répondent à un besoin MLOps réel, mais la jeunesse du projet demande un essai isolé avant d'y confier des traces.

