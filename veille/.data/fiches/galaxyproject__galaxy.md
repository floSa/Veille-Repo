---
schema: 1
depot: galaxyproject/galaxy
source_readme_sha: 9df9f22e4212d6f3
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [version de Python]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: surveiller
---

# galaxyproject/galaxy

> **Plateforme web** d'analyse scientifique reproductible, surtout pour chercheurs et bio-informaticiens.

## Le problème
Enchaîner des outils d'analyse en ligne de commande rend les résultats difficiles à reproduire et inaccessibles aux non-programmeurs.

## Ce que ça fait vraiment
Un client Vue appelle une API Python qui lance des outils déclarés dans `tools/`, avec leurs données de référence. Les outils s'installent depuis le Tool Shed ou s'ajoutent à la main, et la documentation couvre l'administration d'un serveur.

## Comment c'est branché
```mermaid
flowchart TD
  A["client/src Vue"] --> B["lib/galaxy"]
  C["run.sh"] --> B
  B --> D["tools"]
  B --> E["tool-data"]
  F["config"] --> B
  G["lib/tool_shed"] --> B
```

## Essayer
```bash
python -V
sh run.sh
```
Puis ouvrir `http://localhost:8080`.

## Coût et pièges
Python 3.10 ou plus. Les dépendances de tous les outils ne sont pas incluses : à installer depuis l'administration. Projet vaste, 2 846 tickets ouverts.

## Ce que ce n'est pas
Pas un orchestrateur MLOps généraliste ni un simple paquet Python : c'est un serveur à exploiter.

## Alternatives
Aucune citée dans le README.

## Pour toi
À surveiller : référence pour la reproductibilité des workflows scientifiques, pertinente surtout en bio-informatique.

