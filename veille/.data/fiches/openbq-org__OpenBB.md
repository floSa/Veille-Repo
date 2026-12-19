---
schema: 1
depot: openbq-org/OpenBB
source_readme_sha: 4a7df430d0e8fdbb
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: pip
prerequis: [version de Python]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: adopter
---

# openbq-org/OpenBB

> Couche d'intégration de données financières : un Python, un workspace, des API REST et des serveurs MCP.

## Le problème
Les données de marché viennent de sources propriétaires, sous licence ou publiques, chacune avec son interface. Les brancher aux notebooks, tableurs et agents IA demande un code de colle répété.

## Ce que ça fait vraiment
Le paquet `openbb` donne un accès unifié, par exemple `obb.equity.price.historical("AAPL")` puis `to_dataframe()`. La commande `openbb-api` lance un serveur FastAPI local sur le port 6900, que l'on connecte à OpenBB Workspace. Un CLI séparé (`openbb-cli`) existe. Principe annoncé : connecter une fois, consommer partout (Python, Excel, MCP, REST).

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  S["Sources de données"] --> ODP["Paquet openbb"]
  ODP --> PY["Python et DataFrame"]
  ODP --> API["openbb-api FastAPI :6900"]
  API --> WS["OpenBB Workspace"]
  ODP --> MCP["Serveurs MCP"]
```

## Essayer
```bash
pip install openbb
openbb-api
pip install openbb-cli
```
```python
from openbb import obb
output = obb.equity.price.historical("AAPL")
df = output.to_dataframe()
```

## Coût et pièges
La bibliothèque est gratuite. Python 3.11 à 3.14. Certaines sources de données demandent leurs propres clés. Le Workspace est une interface distincte, avec un compte. Le catalogue ne reconnaît pas la licence : à vérifier.

## Ce que ce n'est pas
Pas un conseil financier : le README précise que les données ne sont pas forcément exactes. Le Workspace n'est pas dans le dépôt.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À adopter pour un profil data qui touche à la finance : une API Python unique évite d'écrire chaque connecteur. Vérifie la licence avant un usage commercial.

