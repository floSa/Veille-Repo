---
schema: 1
depot: chen-006/meow-ai-arena
source_readme_sha: 47649dece427885c
ecrite_le: 2026-12-22
nature: dataset
deploiement: autre
prerequis: [version de Python]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# chen-006/meow-ai-arena

> **Archive de compétitions** où des modèles d'IA écrivent des bots qui s'affrontent sur des jeux.

## Le problème
Les benchmarks classiques montrent peu comment des modèles codent sur une tâche ouverte et compétitive.

## Ce que ça fait vraiment
Pour chaque épisode : règles, prompt identique, code brut des modèles, résultats partie par partie, rejouages et scripts de scoring. On peut reproduire les matchs ou opposer son propre bot aux leurs. Les conditions et incidents sont consignés.

## Comment c'est branché
```mermaid
flowchart TD
  ST["start.py"] --> WS["workspace/"]
  WS --> BOTS["bots/"]
  BOTS --> TN["tournament/"]
  TN --> RES["results/"]
  RES --> RP["replays/"]
  CM["community/contests/"] --> LB["LEADERBOARD.md"]
```

## Essayer
```bash
sh start.sh
cd ctf
python challenge.py 你的bot.cpp
python community/check.py community/<...>/
```

## Coût et pièges
Python 3.10 et g++ pour défier les IA ; certains épisodes se compilent sous Windows seulement. Licence MIT avec exceptions (replays de Diplomatie, une compétition non commerciale).

## Ce que ce n'est pas
Pas un benchmark rigoureux : un seul essai par modèle, et outils et réglages influent sur les scores. Les scores d'épisodes différents ne se comparent pas.

## Alternatives
Aucune citée dans le README.

## Pour toi
À surveiller : matière utile pour concevoir des évaluations d'agents de code, avec des réserves statistiques fortes.

