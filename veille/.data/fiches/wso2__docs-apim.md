---
schema: 1
depot: wso2/docs-apim
source_readme_sha: 260fc5fd9e6614da
ecrite_le: 2026-12-22
nature: doc
deploiement: pip
prerequis: [version de Python]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# wso2/docs-apim

> **Sources de la documentation** de WSO2 API Manager, pour administrateurs et développeurs d'API.

## Le problème
Une plateforme de gestion d'API a une surface large à documenter.
Les contributeurs doivent voir le rendu avant de proposer un changement.

## Ce que ça fait vraiment
Le Markdown sous `en/docs` est rendu par MkDocs, avec des hooks dans `en/hooks.py`.
Les domaines couverts : conception d'API, portail développeur, passerelle, passerelle IA, sécurité, administration.
Un serveur local sert le site sur le port 8000, en rechargement partiel avec `--dirtyreload`.

## Comment c'est branché
```mermaid
flowchart TD
C["Contributeur"] --> D["en/docs"]
M["MkDocs"] --> D
M --> H["en/hooks.py"]
H --> CF["configuration du site"]
M --> S["Site publié"]
U["Utilisateur API Manager"] --> S
```

## Essayer
```bash
git clone https://github.com/[git-username]/docs-apim.git
cd docs-apim/en/
pip3 install -r requirements.txt
python3 -m mkdocs serve
```

## Coût et pièges
Python 3 nécessaire pour le plugin PDF.
Remettre `strict: true` dans `mkdocs.yml` avant toute pull request.

## Ce que ce n'est pas
Pas le produit API Manager.
Les consignes mentionnant Python 2 sont datées.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer sauf si ton entreprise exploite WSO2, seule raison de lire la section passerelle IA.

