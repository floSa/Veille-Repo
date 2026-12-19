---
schema: 1
depot: google-research/harness2
source_readme_sha: 17639ac4194bb5c0
ecrite_le: 2026-12-19
nature: outil
deploiement: pip
prerequis: [version de Python, clé d'API, service tiers, Docker]
cout: clé d'API à ta charge
maturite: expérimental
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# google-research/harness2

> Cadre de recherche qui affine automatiquement le harnais d'un agent (prompts, outils, mémoire), pour qui optimise des agents.

## Le problème
Le harnais autour d'un modèle (prompts, outils, skills) est réglé à la main et ne s'adapte pas à des tâches inédites.

## Ce que ça fait vraiment
Boucle « proposer, sonder, composer » : propose des modifications du harnais, les teste sur la même tâche et compose un harnais raffiné sans vérité terrain. Un second niveau garde un harnais d'amélioration persistant. Huit composants éditables, exécuteurs OpenCode ou Codex, bancs JobBench, LAB et WorkBuddy-Bench. Gains annoncés jusqu'à 11,5 points sur WorkBuddy-Bench.

## Comment c'est branché
```mermaid
flowchart TD
  RS["cli/run_sweep.py"] --> RE["core/recursion.py"]
  RE --> PR["core/proposer.py"]
  RE --> EX["substrate/opencode.py ou codex.py"]
  EX --> BN["benchmarks/lab.py"]
  RE --> JD["core/judge.py"]
  JD --> RP["cli/report.py"]
```

## Essayer
```bash
uv venv --python 3.12 .venv
source .venv/bin/activate
uv pip install -e '.[render]'
harness2-demo --output runs/demo --k 2
```

## Coût et pièges
La démo locale n'exige aucun identifiant. Les bancs demandent Vertex AI et gcloud, Node.js 20+, Docker pour WorkBuddy-Bench ; les appels modèles sont facturés. L'accès réseau de l'exécuteur n'est pas restreint : les réponses des bancs peuvent être trouvées en ligne.

## Ce que ce n'est pas
Pas un produit Google supporté, ni éligible au programme de primes de sécurité. Pas un agent prêt à l'emploi : un outil d'optimisation de harnais, évalué sur trois bancs.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Surveiller : intéressant pour la recherche sur l'optimisation d'agents, mais coûteux et sur Vertex AI.

