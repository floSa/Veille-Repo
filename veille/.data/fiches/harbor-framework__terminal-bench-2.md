---
schema: 1
depot: harbor-framework/terminal-bench-2
source_readme_sha: 7dfa9992c45c7e30
ecrite_le: 2026-12-22
nature: dataset
deploiement: pip
prerequis: [Docker, clé d'API, version de Python]
cout: clé d'API à ta charge
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: adopter
---

# harbor-framework/terminal-bench-2

> **Benchmark de tâches** en terminal pour évaluer agents et modèles de langage en conteneur.

## Le problème
Juger un agent sur quelques essais manuels ne dit rien de fiable. Il faut des tâches réalistes, isolées et vérifiables automatiquement.

## Ce que ça fait vraiment
Chaque tâche est un dossier avec consigne, métadonnées, image Docker, solution de référence et tests. Harbor les télécharge et les exécute en parallèle avec l'agent choisi. Les tâches vont du débogage asynchrone à la correction de failles.

## Comment c'est branché
```mermaid
flowchart TD
  toml["task.toml"] --> instr["instruction.md"]
  toml --> env["environment/Dockerfile"]
  env --> sol["solution/solve.sh"]
  env --> test["tests/test.sh"]
  test --> py["tests/test_outputs.py"]
```

## Essayer
```bash
uv tool install harbor
uv run harbor run --dataset terminal-bench@2.0 \
   --agent oracle \
   --n-concurrent 4
```

## Coût et pièges
Docker est nécessaire. Avec un vrai agent, il faut une clé d'API et le coût en tokens d'un jeu complet est à ta charge ; mesure-le sur une tâche avant.

## Ce que ce n'est pas
Ce n'est pas le harnais d'exécution : il est séparé, sous le nom Harbor. Un bon score ne prouve pas la réussite sur ton propre code.

## Alternatives
laude-institute/terminal-bench : l'ancienne version, avec son harnais d'origine.

## Pour toi
À adopter pour comparer des agents ou modèles en ligne de commande : tâches vérifiées par tests et exécution reproductible.

